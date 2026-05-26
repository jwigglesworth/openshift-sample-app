# Kubernetes Deployment Guide

This guide explains how to deploy the sample application on a standard Kubernetes cluster (non-OpenShift).

## 🔄 Kubernetes vs OpenShift Compatibility

### ✅ Compatible Resources (No Changes Needed)

The following manifests work on both Kubernetes and OpenShift without modification:

- **`deployment.yaml`** - Standard Kubernetes Deployment
- **`service.yaml`** - Standard Kubernetes Service
- **`configmap.yaml`** - Standard Kubernetes ConfigMap

### 🔀 Platform-Specific Resources

| Resource | OpenShift | Kubernetes |
|----------|-----------|------------|
| External Access | `route.yaml` (Route) | `ingress.yaml` (Ingress) |
| API Version | `route.openshift.io/v1` | `networking.k8s.io/v1` |

## 📋 Prerequisites for Kubernetes

- `kubectl` CLI installed
- Access to a Kubernetes cluster (v1.19+)
- Ingress controller installed (NGINX, Traefik, etc.)
- Optional: cert-manager for automatic TLS certificates

## 🚀 Deployment on Kubernetes

### 1. Create Namespace

```bash
kubectl create namespace sample-app
```

### 2. Deploy Application (Without Ingress)

```bash
# Apply all manifests except route.yaml
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml
kubectl apply -f manifests/configmap.yaml
```

### 3. Configure Ingress

#### Option A: Using the Provided Ingress Manifest

Edit `manifests/ingress.yaml` and update:
- `spec.rules[0].host` - Your domain name
- `spec.tls[0].hosts` - Your domain name
- `spec.ingressClassName` - Your ingress controller class

```bash
# Edit the ingress file
vim manifests/ingress.yaml

# Apply the ingress
kubectl apply -f manifests/ingress.yaml
```

#### Option B: Using kubectl expose (Simple, No TLS)

```bash
# For LoadBalancer (cloud providers)
kubectl expose service httpd-sample --type=LoadBalancer --name=httpd-sample-lb -n sample-app

# For NodePort (local clusters)
kubectl expose service httpd-sample --type=NodePort --name=httpd-sample-np -n sample-app
```

### 4. Verify Deployment

```bash
# Check all resources
kubectl get all -n sample-app

# Check deployment
kubectl get deployment httpd-sample -n sample-app

# Check pods
kubectl get pods -n sample-app

# Check service
kubectl get svc httpd-sample -n sample-app

# Check ingress (if using)
kubectl get ingress httpd-sample -n sample-app
```

## 🌐 Accessing the Application

### With Ingress

```bash
# Get ingress details
kubectl describe ingress httpd-sample -n sample-app

# Access via configured domain
curl https://httpd-sample.example.com
```

### With LoadBalancer

```bash
# Get external IP
kubectl get svc httpd-sample-lb -n sample-app

# Access via external IP
curl http://<EXTERNAL-IP>:8080
```

### With NodePort

```bash
# Get node port
kubectl get svc httpd-sample-np -n sample-app

# Access via node IP and port
curl http://<NODE-IP>:<NODE-PORT>
```

### Port Forward (Testing/Development)

```bash
# Forward local port to service
kubectl port-forward svc/httpd-sample 8080:8080 -n sample-app

# Access locally
curl http://localhost:8080
```

## 🔐 TLS Configuration

### Option 1: Manual TLS Secret

```bash
# Create TLS secret from certificate files
kubectl create secret tls httpd-sample-tls \
  --cert=path/to/tls.crt \
  --key=path/to/tls.key \
  -n sample-app
```

### Option 2: cert-manager (Automatic)

1. Install cert-manager:
```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml
```

2. Create ClusterIssuer:
```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

3. Update ingress.yaml annotations:
```yaml
annotations:
  cert-manager.io/cluster-issuer: "letsencrypt-prod"
```

## 🎯 Ingress Controller Setup

### NGINX Ingress Controller

```bash
# Install NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.1/deploy/static/provider/cloud/deploy.yaml

# Verify installation
kubectl get pods -n ingress-nginx
```

### Traefik Ingress Controller

```bash
# Using Helm
helm repo add traefik https://traefik.github.io/charts
helm install traefik traefik/traefik -n traefik --create-namespace

# Verify installation
kubectl get pods -n traefik
```

## 📊 Monitoring and Logs

```bash
# View pod logs
kubectl logs -f deployment/httpd-sample -n sample-app

# View events
kubectl get events -n sample-app --sort-by='.lastTimestamp'

# Describe resources
kubectl describe deployment httpd-sample -n sample-app
kubectl describe pod <pod-name> -n sample-app
kubectl describe ingress httpd-sample -n sample-app
```

## 🔄 Differences from OpenShift

| Feature | OpenShift | Kubernetes |
|---------|-----------|------------|
| **CLI Tool** | `oc` | `kubectl` |
| **External Access** | Route (built-in) | Ingress (requires controller) |
| **TLS Termination** | Automatic with Route | Manual or cert-manager |
| **Security Context** | Restricted by default | More permissive |
| **Image Registry** | Built-in registry | External registry needed |
| **Projects** | Projects (with RBAC) | Namespaces |

## 🛠️ Complete Kubernetes Deployment Script

```bash
#!/bin/bash

# Set namespace
NAMESPACE="sample-app"

# Create namespace
kubectl create namespace $NAMESPACE

# Deploy application
kubectl apply -f manifests/configmap.yaml -n $NAMESPACE
kubectl apply -f manifests/deployment.yaml -n $NAMESPACE
kubectl apply -f manifests/service.yaml -n $NAMESPACE

# Wait for deployment
kubectl wait --for=condition=available --timeout=60s \
  deployment/httpd-sample -n $NAMESPACE

# Check status
kubectl get all -n $NAMESPACE

# For Ingress (update domain first!)
# kubectl apply -f manifests/ingress.yaml -n $NAMESPACE

# For LoadBalancer
# kubectl expose service httpd-sample --type=LoadBalancer \
#   --name=httpd-sample-lb -n $NAMESPACE

# For NodePort
# kubectl expose service httpd-sample --type=NodePort \
#   --name=httpd-sample-np -n $NAMESPACE

echo "Deployment complete!"
echo "Use 'kubectl port-forward svc/httpd-sample 8080:8080 -n $NAMESPACE' to test locally"
```

## 🧹 Cleanup

```bash
# Delete all resources
kubectl delete namespace sample-app

# Or delete individual resources
kubectl delete -f manifests/ -n sample-app
```

## 🔍 Troubleshooting

### Pod Not Starting

```bash
# Check pod status
kubectl get pods -n sample-app

# View pod logs
kubectl logs <pod-name> -n sample-app

# Describe pod
kubectl describe pod <pod-name> -n sample-app
```

### Ingress Not Working

```bash
# Check ingress controller is running
kubectl get pods -n ingress-nginx

# Check ingress resource
kubectl describe ingress httpd-sample -n sample-app

# Check ingress controller logs
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

### Service Not Accessible

```bash
# Check service endpoints
kubectl get endpoints httpd-sample -n sample-app

# Test service internally
kubectl run test-pod --rm -it --image=curlimages/curl -- \
  curl http://httpd-sample.sample-app.svc.cluster.local:8080
```

## 📚 Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [cert-manager Documentation](https://cert-manager.io/docs/)
- [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/)

## ✅ Kubernetes Compatibility Checklist

- [x] Deployment manifest is Kubernetes-native
- [x] Service manifest is Kubernetes-native
- [x] ConfigMap manifest is Kubernetes-native
- [x] Ingress manifest provided for external access
- [x] No OpenShift-specific features used in core manifests
- [x] Works with standard Kubernetes clusters (v1.19+)
- [x] Compatible with major cloud providers (AWS, GCP, Azure)
- [x] Compatible with local clusters (minikube, kind, k3s)

---

**Note:** The application is fully compatible with standard Kubernetes. The only difference is using Ingress instead of OpenShift Routes for external access.