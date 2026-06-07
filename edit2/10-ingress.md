# 🧩 Problem Statement(Ingress with HTTPS)

<details>
<summary>Click to expand the problem statement</summary>

There is an existing web application running in the `production` namespace behind a Service named **`web-service`**.

Your goal is to publish this application externally using an **Ingress** with **HTTPS**.

Create an Ingress resource called **`web-ingress`** in the `production` namespace with these requirements:

* Accept traffic for the hostname **`web.k8s.local`**
* Forward **all paths** (`/`) to the existing **web Service**
* Terminate TLS using the existing Secret **`web-ingress-tls`**
* Ensure plain HTTP requests are automatically **redirected to HTTPS**

You can validate the setup using:

```bash
curl -Lk https://web.k8s.local:32000
```

</details>

---

# 🛠 Setup Practice Scenario

<details>
<summary>Click to expand setup steps</summary>


| Script | Purpose |
|--------|---------|
| `setup_q10_problem_scenario.sh` | Installs ingress-nginx, deploys app, creates TLS secret — run before practice (re-run anytime) |

---

### 📥 Script 1: setup_q10_problem_scenario.sh
```bash
#!/bin/bash
# ============================================================
# CKS Practice | Q10: Ingress with HTTPS
# Installs ingress-nginx, deploys web app, creates TLS secret
# Run on: controlplane node
# ============================================================

set -euo pipefail

NAMESPACE="production"
HOSTNAME="web.k8s.local"
TLS_DIR="$HOME/tls"

echo ""
echo "==========================================="
echo " CKS Q10 — Setting up Ingress HTTPS scenario..."
echo "==========================================="
echo ""

# ── Step 1: Clean only user-modified state ───────────────────
echo "[1/6] Cleaning up previous Q10 state..."

# User-applied ingress resource
kubectl delete ingress web-ingress -n "$NAMESPACE" --ignore-not-found

# TLS secret — will be regenerated fresh
kubectl delete secret web-ingress-tls -n "$NAMESPACE" --ignore-not-found

# Leftover yaml files from previous practice
rm -f "$HOME"/*.yaml "$HOME"/*.yml

# TLS dir — regenerated every run
rm -rf "$TLS_DIR"

echo "  Previous state cleaned."

# ── Step 2: Install ingress-nginx (skip if already running) ──
echo "[2/6] Checking ingress-nginx..."

if kubectl get namespace ingress-nginx &>/dev/null && \
   kubectl get pods -n ingress-nginx \
       -l app.kubernetes.io/component=controller \
       --no-headers 2>/dev/null | grep -q Running; then
    echo "  ingress-nginx already running — skipping install."
else
    echo "  Installing ingress-nginx..."
    kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.0/deploy/static/provider/cloud/deploy.yaml

    echo "  Patching ingress-nginx service to NodePort..."
    kubectl patch svc ingress-nginx-controller \
        -n ingress-nginx \
        -p '{"spec": {"type": "NodePort"}}'

    echo "  Setting nodePort 32000 for HTTPS..."
    kubectl patch svc ingress-nginx-controller \
        -n ingress-nginx \
        -p '{"spec": {"ports": [{"port": 443, "targetPort": 443, "nodePort": 32000, "protocol": "TCP", "name": "https"}]}}'

    echo "  Waiting for ingress-nginx controller to be Ready..."
    kubectl wait --for=condition=ready pod \
        -l app.kubernetes.io/component=controller \
        -n ingress-nginx --timeout=180s
    echo "  ingress-nginx installed and ready."
fi

# ── Step 3: Add /etc/hosts entry (once) ──────────────────────
echo "[3/6] Checking /etc/hosts entry..."

NODE_IP=$(kubectl get nodes \
    --selector='node-role.kubernetes.io/control-plane' \
    -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

if grep -q "$HOSTNAME" /etc/hosts; then
    echo "  /etc/hosts entry already present — skipping."
else
    echo "$NODE_IP $HOSTNAME" | sudo tee -a /etc/hosts > /dev/null
    echo "  Added: $NODE_IP $HOSTNAME"
fi

# ── Step 4: Ensure namespace + app deployed ───────────────────
echo "[4/6] Ensuring namespace and web app are deployed..."

if kubectl get deployment web-deployment -n "$NAMESPACE" &>/dev/null; then
    echo "  web-deployment already exists — skipping."
else
    kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: $NAMESPACE
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
  namespace: $NAMESPACE
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
  namespace: $NAMESPACE
spec:
  selector:
    app: web
  ports:
  - name: http
    port: 80
    targetPort: 80
EOF

    echo "  Waiting for web-deployment to be Ready..."
    kubectl wait --for=condition=available deployment/web-deployment \
        -n "$NAMESPACE" --timeout=120s
    echo "  web-deployment is Ready."
fi

# ── Step 5: Generate TLS cert + create secret ────────────────
echo "[5/6] Generating TLS certificate and creating secret..."

mkdir -p "$TLS_DIR"

openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout "$TLS_DIR/web.k8s.local.key" \
    -out "$TLS_DIR/web.k8s.local.crt" \
    -subj "/CN=$HOSTNAME" 2>/dev/null

kubectl -n "$NAMESPACE" create secret tls web-ingress-tls \
    --cert="$TLS_DIR/web.k8s.local.crt" \
    --key="$TLS_DIR/web.k8s.local.key"
echo "  TLS secret web-ingress-tls created in $NAMESPACE."

# ── Step 6: Verify scenario state ────────────────────────────
echo "[6/6] Verifying scenario state..."

kubectl get svc,deploy -n "$NAMESPACE"
echo ""
kubectl get secret web-ingress-tls -n "$NAMESPACE"

echo ""
echo "✅ Q10 scenario is ready!"
echo ""
echo "Start the Solution!"
echo ""
```

</details>

---

# ✅ Solution

<details>
<summary>Click to expand the solution</summary>

Create an Ingress manifest like the one below and apply it.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - web.k8s.local
    secretName: web-ingress-tls
  rules:
  - host: web.k8s.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

Apply it:

```
kubectl apply -f web-ingress.yaml
```

Verify:

```
kubectl get ingress -n production
```

Test:

```
curl -Lk https://web.k8s.local:32000
```

</details>

---

# ↩️ Restore Cluster State


<details>
<summary>Click to expand setup steps</summary>


| Script | Purpose |
|--------|---------|
| `reset_q10_baseline.sh` | Removes namespace, Ingress and hosts entry |

---

### 🧹 Script: reset_q10_baseline.sh
```bash
#!/bin/bash
# ============================================================
# CKS Practice | Q10: Ingress with HTTPS
# Removes production namespace, Ingress and hosts entry
# Run on: controlplane node
# ============================================================

set -euo pipefail

NAMESPACE="production"
HOSTNAME="web.k8s.local"
TLS_DIR="$HOME/tls"

echo ""
echo "==========================================="
echo " CKS Q10 — Restoring cluster to baseline..."
echo "==========================================="
echo ""

# ── Step 1: Delete namespace (removes all resources inside) ──
echo "[1/3] Deleting production namespace..."

kubectl delete namespace "$NAMESPACE" --ignore-not-found
echo "  Namespace and all resources removed."

# ── Step 2: Remove /etc/hosts entry ──────────────────────────
echo "[2/3] Removing /etc/hosts entry..."

sudo sed -i "/$HOSTNAME/d" /etc/hosts
echo "  /etc/hosts entry removed."

# ── Step 3: Remove TLS dir ────────────────────────────────────
echo "[3/3] Removing TLS files..."

rm -rf "$TLS_DIR"
rm -f "$HOME"/*.yaml "$HOME"/*.yml
echo "  TLS files removed."

# ── Step 4: Uninstall ingress-nginx ──────────────────────────
echo "[4/4] Uninstalling ingress-nginx..."

kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.0/deploy/static/provider/cloud/deploy.yaml \
    --ignore-not-found 2>/dev/null || true

kubectl delete namespace ingress-nginx --ignore-not-found
echo "  ingress-nginx removed."

echo ""
echo "✅ Cluster is back to baseline!"
echo "   Safe to move to next problem. 🚀"
echo ""
```

</details>

---