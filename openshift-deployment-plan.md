# OpenShift Application Deployment Plan

## Overview
This plan outlines the steps to create, deploy, and test a sample application on the OpenShift cluster at `https://console-openshift-console.apps-crc.testing`, with all deployment code stored in a private GitHub repository.

## Prerequisites
- OpenShift CLI (`oc`) installed
- Access to OpenShift cluster at `https://console-openshift-console.apps-crc.testing`
- Access to GitHub at `github.com`
- Git installed and configured

## Architecture

```mermaid
graph LR
    A[Local Development] --> B[GitHub]
    B --> C[OpenShift Cluster]
    C --> D[Deployed Application]
    D --> E[External Access via Route]
```

## Deployment Workflow

### Phase 1: Environment Setup
1. **Verify OpenShift CLI Installation**
   - Check if `oc` command is available
   - Verify version compatibility with OpenShift 4.x

2. **Authenticate to OpenShift**
   - Use `oc login` with cluster URL
   - Obtain authentication token from web console if needed
   - Verify connection with `oc whoami`

### Phase 2: Project Initialization
3. **Create OpenShift Project**
   - Create a new project/namespace for isolation
   - Set appropriate resource quotas and limits
   - Configure RBAC permissions if needed

4. **Create Deployment Manifests**
   - Create Kubernetes/OpenShift YAML files:
     - `deployment.yaml` - Application deployment configuration
     - `service.yaml` - Service definition for internal networking
     - `route.yaml` - Route for external access
     - `configmap.yaml` - Configuration data (if needed)
   - Choose sample application: httpd or nginx from catalog

### Phase 3: Version Control Setup
5. **Create GitHub Repository**
   - Navigate to `github.com`
   - Create new private repository
   - Name: `openshift-sample-app`
   - Add description and initialize with .gitignore

6. **Initialize Local Git Repository**
   - Initialize git in project directory
   - Create `.gitignore` for sensitive files
   - Add all deployment manifests
   - Create initial commit

7. **Push to GitHub**
   - Add remote origin pointing to `github.com`
   - Push main branch with deployment code
   - Verify files are visible in private repository

### Phase 4: Application Deployment
8. **Deploy Application**
   - Apply deployment manifests using `oc apply -f`
   - Use either:
     - Direct catalog deployment: `oc new-app httpd` or `oc new-app nginx`
     - Custom manifests from repository
   - Monitor deployment progress

9. **Verify Deployment**
   - Check deployment status: `oc get deployments`
   - Verify pods are running: `oc get pods`
   - Check pod logs: `oc logs <pod-name>`
   - Ensure all containers are ready

### Phase 5: Expose and Test
10. **Create Route**
    - Expose service to external traffic
    - Use `oc expose service` or apply route manifest
    - Obtain route URL for external access

11. **Test Application**
    - Access application via route URL
    - Verify HTTP response (200 OK)
    - Test basic functionality
    - Check application serves expected content

12. **Verify Health Status**
    - Review application logs
    - Check resource utilization
    - Verify readiness and liveness probes
    - Monitor events: `oc get events`

### Phase 6: Documentation
13. **Create README Documentation**
    - Document deployment steps
    - Include prerequisites and requirements
    - Add troubleshooting section
    - Provide access URLs and credentials

14. **Update Repository**
    - Commit README and any additional docs
    - Push final changes to GitHub
    - Tag release version
    - Update repository description

## Expected Deliverables

1. **GitHub Repository** (`github.com`)
   - Private repository with deployment code
   - Complete deployment manifests
   - Comprehensive README documentation
   - Version controlled configuration

2. **OpenShift Deployment**
   - Running application in dedicated namespace
   - Exposed route for external access
   - Configured services and networking
   - Health monitoring enabled

3. **Documentation**
   - Deployment guide
   - Access instructions
   - Troubleshooting tips
   - Architecture diagrams

## Sample Application Options

### Option 1: HTTPD (Apache Web Server)
- Lightweight web server
- Simple to deploy and test
- Good for static content
- Command: `oc new-app httpd`

### Option 2: NGINX
- High-performance web server
- Efficient resource usage
- Modern configuration
- Command: `oc new-app nginx`

## Success Criteria

- ✅ Application successfully deployed to OpenShift
- ✅ Application accessible via external route
- ✅ All deployment code stored in private GitHub repo
- ✅ Complete documentation available
- ✅ Health checks passing
- ✅ No errors in application logs

## Cleanup (Optional)

For testing purposes, resources can be cleaned up:
```bash
oc delete project <project-name>
```

This removes all resources within the project namespace.

## Next Steps

After plan approval, switch to **Code** or **Advanced** mode to execute the deployment steps.