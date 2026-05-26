# OpenShift Sample Application

A sample HTTPD web application deployed on OpenShift with complete Kubernetes manifests and automated deployment configuration.

> **✨ Kubernetes Compatible:** This application works on both OpenShift and standard Kubernetes clusters. See [`KUBERNETES.md`](KUBERNETES.md) for Kubernetes-specific deployment instructions.

## 🚀 Overview

This project demonstrates a production-ready deployment of an Apache HTTPD web server on OpenShift, featuring:

- Custom HTML content served via ConfigMap
- Health checks (liveness and readiness probes)
- Resource limits and requests
- TLS-enabled external routing
- Proper service networking
- Complete Kubernetes/OpenShift manifests

## 📋 Prerequisites

- OpenShift CLI (`oc`) version 4.x or higher
- Access to an OpenShift cluster
- Git installed and configured
- GitHub account (for repository hosting)

## 🏗️ Architecture

```
┌─────────────────┐
│  GitHub Repo    │
│  (Source Code)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   OpenShift     │
│    Cluster      │
├─────────────────┤
│  • Deployment   │
│  • Service      │
│  • Route (TLS)  │
│  • ConfigMap    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  External URL   │
│  (HTTPS Access) │
└─────────────────┘
```

## 🔄 Platform Compatibility

This application is designed to work on both **OpenShift** and **standard Kubernetes** clusters:

### OpenShift Deployment
- Uses [`manifests/route.yaml`](manifests/route.yaml) for external access
- Built-in TLS termination
- Follow instructions in this README

### Kubernetes Deployment
- Uses [`manifests/ingress.yaml`](manifests/ingress.yaml) for external access
- Requires ingress controller (NGINX, Traefik, etc.)
- See [`KUBERNETES.md`](KUBERNETES.md) for detailed instructions

**Compatible Resources:**
- ✅ [`deployment.yaml`](manifests/deployment.yaml) - Works on both platforms
- ✅ [`service.yaml`](manifests/service.yaml) - Works on both platforms
- ✅ [`configmap.yaml`](manifests/configmap.yaml) - Works on both platforms
- 🔀 [`route.yaml`](manifests/route.yaml) - OpenShift only
- 🔀 [`ingress.yaml`](manifests/ingress.yaml) - Kubernetes only

## 📁 Project Structure

```
.
├── manifests/
│   ├── deployment.yaml    # Application deployment configuration
│   ├── service.yaml       # Service for internal networking
│   ├── route.yaml         # External route with TLS
│   └── configmap.yaml     # Custom HTML content
├── .gitignore             # Git ignore patterns
├── README.md              # This file
└── openshift-deployment-plan.md  # Detailed deployment plan
```

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/jwigglesworth/openshift-sample-app.git
cd openshift-sample-app
```

### 2. Login to OpenShift

```bash
oc login https://api.crc.testing:6443
# Enter your credentials when prompted
```

### 3. Create Project

```bash
oc new-project sample-app --description="Sample application deployment" --display-name="Sample App"
```

### 4. Deploy Application

```bash
oc apply -f manifests/
```

### 5. Verify Deployment

```bash
# Check deployment status
oc get deployments

# Check pod status
oc get pods

# Check service
oc get svc

# Get route URL
oc get route httpd-sample
```

### 6. Access Application

The application will be available at:
```
https://httpd-sample-sample-app.apps-crc.testing
```

**Note:** For local OpenShift clusters (CRC), you may need to accept the self-signed certificate in your browser.

## 📝 Manifest Details

### Deployment (`manifests/deployment.yaml`)

- **Image:** `registry.access.redhat.com/ubi8/httpd-24:latest`
- **Replicas:** 1
- **Resources:**
  - Requests: 128Mi memory, 100m CPU
  - Limits: 256Mi memory, 200m CPU
- **Health Checks:**
  - Liveness probe on port 8080
  - Readiness probe on port 8080
- **Volume Mount:** ConfigMap mounted at `/var/www/html`

### Service (`manifests/service.yaml`)

- **Type:** ClusterIP
- **Ports:**
  - HTTP: 8080
  - HTTPS: 8443

### Route (`manifests/route.yaml`)

- **TLS Termination:** Edge
- **Insecure Traffic:** Redirected to HTTPS
- **Target Port:** 8080 (HTTP)

### ConfigMap (`manifests/configmap.yaml`)

Contains custom HTML content with:
- Responsive design
- Modern styling
- Application status information

## 🔍 Monitoring and Troubleshooting

### Check Pod Logs

```bash
oc logs -f deployment/httpd-sample
```

### Check Pod Events

```bash
oc get events --sort-by='.lastTimestamp'
```

### Describe Resources

```bash
# Describe deployment
oc describe deployment httpd-sample

# Describe pod
oc describe pod <pod-name>

# Describe service
oc describe svc httpd-sample

# Describe route
oc describe route httpd-sample
```

### Common Issues

#### Pod Not Starting

```bash
# Check pod status
oc get pods

# View pod logs
oc logs <pod-name>

# Describe pod for events
oc describe pod <pod-name>
```

#### Route Not Accessible

```bash
# Verify route exists
oc get route

# Check route details
oc describe route httpd-sample

# Verify service endpoints
oc get endpoints httpd-sample
```

## 🔄 Updating the Application

### Update ConfigMap Content

1. Edit `manifests/configmap.yaml`
2. Apply changes:
   ```bash
   oc apply -f manifests/configmap.yaml
   ```
3. Restart deployment to pick up changes:
   ```bash
   oc rollout restart deployment/httpd-sample
   ```

### Scale Application

```bash
# Scale to 3 replicas
oc scale deployment/httpd-sample --replicas=3

# Verify scaling
oc get pods
```

### Update Image

```bash
# Edit deployment
oc edit deployment httpd-sample

# Or use set image
oc set image deployment/httpd-sample httpd=<new-image>
```

## 🧹 Cleanup

To remove all resources:

```bash
# Delete all resources in the project
oc delete all --all -n sample-app

# Or delete the entire project
oc delete project sample-app
```

## 📊 Resource Specifications

| Resource | Value |
|----------|-------|
| CPU Request | 100m |
| CPU Limit | 200m |
| Memory Request | 128Mi |
| Memory Limit | 256Mi |
| Replicas | 1 |
| Container Port | 8080, 8443 |

## 🔐 Security Features

- TLS encryption on external route
- HTTP to HTTPS redirect
- Resource limits to prevent resource exhaustion
- Health checks for automatic recovery
- Non-root container execution
- ConfigMap for configuration (no hardcoded values)

## 📚 Additional Resources

- [OpenShift Documentation](https://docs.openshift.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [HTTPD Container Image](https://catalog.redhat.com/software/containers/ubi8/httpd-24/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is provided as-is for demonstration purposes.

## 👤 Author

**Joe Wigglesworth**
- GitHub: [@jwigglesworth](https://github.com/jwigglesworth)

## ✅ Deployment Checklist

- [x] OpenShift CLI installed and configured
- [x] Authenticated to OpenShift cluster
- [x] Project/namespace created
- [x] Deployment manifest created
- [x] Service manifest created
- [x] Route manifest created
- [x] ConfigMap created with custom content
- [x] All manifests applied successfully
- [x] Pods running and healthy
- [x] Service endpoints configured
- [x] Route accessible externally
- [x] Application tested and verified
- [x] Documentation complete
- [x] Code pushed to GitHub

## 🎯 Success Criteria

✅ Application successfully deployed to OpenShift  
✅ Application accessible via external HTTPS route  
✅ All deployment code stored in private GitHub repository  
✅ Complete documentation available  
✅ Health checks passing  
✅ No errors in application logs  
✅ Custom HTML content displaying correctly  
✅ TLS encryption working properly  

---

**Last Updated:** 2026-05-26  
**OpenShift Version:** 4.21.14  
**Kubernetes Version:** v1.34.6