# K3S Security

To protect all the exposed services, we'll install [CrowdSec](https://www.crowdsec.net/) and the [CrowdSec Traefik Bouncer plugin](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin).

The setup works in three layers:

- **Security Engine**: Reads Traefik's container access logs, detects malicious behavior using the `crowdsecurity/traefik` collection, and stores active ban decisions in the Local API (LAPI).
- **Traefik Bouncer Middleware**: Runs inside Traefik on the `websecure` entrypoint, syncs banned IPs from LAPI in `stream` mode, and blocks malicious requests with `403 Forbidden` before they reach any of our apps.
- **Rate Limit**: Built-in Traefik middlewares attached to `websecure` that cap `rateLimit` and `inFlightReq` with `429 Too Many Requests`.

## Bouncer Secret

Both CrowdSec and Traefik need a shared API key so let's create the `crowdsec` namespace, generate a random key, and store it in both namespaces:

```bash
sudo kubectl create namespace crowdsec
BOUNCER_KEY=$(openssl rand -hex 32)
sudo kubectl create secret generic crowdsec-bouncer-key \
  --from-literal=BOUNCER_KEY_traefik="$BOUNCER_KEY" \
  -n crowdsec
sudo kubectl create secret generic crowdsec-bouncer-key \
  --from-literal=BOUNCER_KEY_traefik="$BOUNCER_KEY" \
  -n kube-system
unset BOUNCER_KEY
```

## Security Engine Installation

Let's create the directory and file `~/k3s/crowdsec/crowdsec.yaml`:

```bash
mkdir -p ~/k3s/crowdsec
vim.tiny ~/k3s/crowdsec/crowdsec.yaml
```

Inside the file, let's put:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: crowdsec
  namespace: kube-system

spec:
  repo: https://crowdsecurity.github.io/helm-charts
  chart: crowdsec
  targetNamespace: crowdsec
  createNamespace: true
  valuesContent: |-
    container_runtime: containerd

    agent:
      acquisition:
        - namespace: kube-system
          podName: traefik-*
          program: traefik
      env:
        - name: COLLECTIONS
          value: "crowdsecurity/traefik"

    lapi:
      env:
        - name: BOUNCER_KEY_traefik
          valueFrom:
            secretKeyRef:
              name: crowdsec-bouncer-key
              key: BOUNCER_KEY_traefik

    config:
      config.yaml.local: |
        api:
          client:
            unregister_on_exit: true
          server:
            auto_registration:
              enabled: true
              token: "${REGISTRATION_TOKEN}"
              allowed_ranges:
                - "127.0.0.1/32"
                - "192.168.0.0/16"
                - "10.0.0.0/8"
                - "172.16.0.0/12"
```

Now apply the manifest and wait until both `crowdsec-lapi` and `crowdsec-agent` pods are `1/1 Running`:

```bash
sudo kubectl apply -f ~/k3s/crowdsec/crowdsec.yaml
sudo kubectl get pods -n crowdsec -w
```

## Bouncer

With the Security Engine running, let's connect Traefik to CrowdSec.

### Bouncer Middleware

First, let's create the Traefik `Middleware`:

```bash
vim.tiny ~/k3s/crowdsec/crowdsec-middleware.yaml
```

Inside the file, let's put:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: crowdsec-bouncer
  namespace: kube-system

spec:
  plugin:
    bouncer:
      enabled: true
      crowdsecMode: stream
      updateIntervalSeconds: 15
      crowdsecLapiScheme: http
      crowdsecLapiHost: crowdsec-service.crowdsec.svc.cluster.local:8080
      crowdsecLapiKeyFile: /etc/traefik/crowdsec/BOUNCER_KEY_traefik
```

And apply it with:

```bash
sudo kubectl apply -f ~/k3s/crowdsec/crowdsec-middleware.yaml
```

### Rate Limit and In-Flight Request Middlewares

Before updating Traefik, let's also create `Middleware` in `kube-system`:

Let's create `~/k3s/traefik/traefik-rate-limit.yaml`:

```bash
vim.tiny ~/k3s/traefik/traefik-rate-limit.yaml
```

Inside the file, let's put:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: rate-limit
  namespace: kube-system

spec:
  rateLimit:
    average: 100
    burst: 200
    period: 1s
    sourceCriterion:
      ipStrategy:
        depth: 0
---
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: in-flight-req
  namespace: kube-system

spec:
  inFlightReq:
    amount: 50
    sourceCriterion:
      ipStrategy:
        depth: 0
```

And apply it with:

```bash
sudo kubectl apply -f ~/k3s/traefik/traefik-rate-limit.yaml
```

### Update Traefik Configuration

Now we need to update Traefik's `HelmChartConfig` to configure:

1. **`service.spec.externalTrafficPolicy: Local`**: Prevents K3S's from masking visitor IPs, so Traefik and CrowdSec see the real IP.
2. **`logs.access`**: Enables JSON access logs on stdout so `crowdsec-agent` read them.
3. **`experimental.plugins.bouncer`**: Downloads the [crowdsec-bouncer-traefik-plugin](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin/releases).
4. **`volumes`**: Mounts the `crowdsec-bouncer-key` Secret.
5. **`ports.websecure.middlewares`**: Attaches `kube-system-crowdsec-bouncer@kubernetescrd`, `kube-system-in-flight-req@kubernetescrd` and `kube-system-rate-limit@kubernetescrd` to the HTTPS entrypoint.

> [!IMPORTANT]
> Applying this, replaces the `HelmChartConfig` created in [K3S Setup](K3S%20Setup.md) (`~/k3s/traefik/traefik-redirect.yaml`).

Let's create `~/k3s/traefik/traefik-crowdsec.yaml`:

```bash
vim.tiny ~/k3s/traefik/traefik-crowdsec.yaml
```

Inside the file, let's put:

```yaml
apiVersion: helm.cattle.io/v1
kind: HelmChartConfig
metadata:
  name: traefik
  namespace: kube-system

spec:
  valuesContent: |-
    service:
      spec:
        externalTrafficPolicy: Local

    logs:
      access:
        enabled: true
        format: json
        fields:
          headers:
            defaultmode: drop
            names:
              User-Agent: keep

    experimental:
      plugins:
        bouncer:
          moduleName: github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin
          version: v1.8.2

    volumes:
      - name: crowdsec-bouncer-key
        mountPath: /etc/traefik/crowdsec
        type: secret

    ports:
      web:
        redirections:
          entryPoint:
            to: websecure
            scheme: https
            permanent: true
      websecure:
        middlewares:
          - kube-system-crowdsec-bouncer@kubernetescrd
          - kube-system-in-flight-req@kubernetescrd
          - kube-system-rate-limit@kubernetescrd
```

Apply it and wait for Traefik to start:

```bash
sudo kubectl apply -f ~/k3s/traefik/traefik-crowdsec.yaml
sudo kubectl get pods -n kube-system -w
```

## Next Step

With our cluster protected by CrowdSec, we are ready to deploy our applications -> [App Deployment](App%20Deployment.md)
