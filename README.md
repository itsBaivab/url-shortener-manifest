# URL Shortener Kustomize Deployment

This directory contains Kustomize configurations for deploying the URL Shortener microservices application across different environments.

## Directory Structure

```
k8s/
├── kustomization.yaml          # Base kustomization
├── namespace.yaml              # Namespace definition
├── 01-postgres.yaml            # PostgreSQL deployment
├── 02-redis.yaml               # Redis deployment
├── 03-rabbitmq.yaml            # RabbitMQ deployment
├── 04-link-service.yaml        # Link service deployment
├── 05-redirect-service.yaml    # Redirect service deployment
├── 06-stats-service.yaml       # Stats service deployment
├── 07-notification-service.yaml # Notification service deployment
├── 08-nginx-gateway.yaml       # Nginx gateway deployment
├── 09-monitoring.yaml          # Monitoring stack
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml  # Development overlay
    │   ├── replicas-patch.yaml # Dev replica configuration
    │   └── resources-patch.yaml # Dev resource limits
    ├── staging/
    │   ├── kustomization.yaml  # Staging overlay
    │   ├── replicas-patch.yaml # Staging replica configuration
    │   └── resources-patch.yaml # Staging resource limits
    └── prod/
        ├── kustomization.yaml  # Production overlay
        ├── replicas-patch.yaml # Production replica configuration
        ├── resources-patch.yaml # Production resource limits
        └── hpa-patch.yaml      # Horizontal Pod Autoscaler
```

## Prerequisites

1. **Kustomize** - Install kustomize CLI
   ```bash
   curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh" | bash
   sudo mv kustomize /usr/local/bin/
   ```

2. **kubectl** - Ensure kubectl is installed and configured
   ```bash
   kubectl version --client
   ```

3. **Kubernetes Cluster** - Access to a Kubernetes cluster (local, cloud, or managed)

## Quick Start

### Deploy to Development Environment

```bash
# Apply development configuration
kubectl apply -k k8s/overlays/dev/

# Check deployment status
kubectl get pods -n url-shortener-dev

# Get services
kubectl get svc -n url-shortener-dev

# Access the application (if using NodePort)
kubectl port-forward svc/dev-nginx-gateway-v1 8080:80 -n url-shortener-dev
```

### Deploy to Staging Environment

```bash
# Apply staging configuration
kubectl apply -k k8s/overlays/staging/

# Check deployment status
kubectl get pods -n url-shortener-staging

# Check LoadBalancer IP (if using cloud provider)
kubectl get svc staging-nginx-gateway-v1 -n url-shortener-staging
```

### Deploy to Production Environment

```bash
# Apply production configuration
kubectl apply -k k8s/overlays/prod/

# Check deployment status
kubectl get pods -n url-shortener-prod

# Check HPA status
kubectl get hpa -n url-shortener-prod

# Check LoadBalancer IP
kubectl get svc prod-nginx-gateway-v1 -n url-shortener-prod
```

## Environment Configurations

### Development (dev)
- **Namespace**: `url-shortener-dev`
- **Replicas**: 1 per service
- **Resources**: Minimal (64Mi RAM, 50m CPU)
- **Service Type**: NodePort (30080)
- **Database**: `urlshortener_dev`

### Staging (staging)
- **Namespace**: `url-shortener-staging`
- **Replicas**: 2 for core services, 1 for auxiliary
- **Resources**: Medium (128Mi RAM, 100m CPU)
- **Service Type**: LoadBalancer
- **Database**: `urlshortener_staging`

### Production (prod)
- **Namespace**: `url-shortener-prod`
- **Replicas**: 3-5 per service
- **Resources**: High (256Mi+ RAM, 200m+ CPU)
- **Service Type**: LoadBalancer with SSL
- **Database**: `urlshortener_prod`
- **Auto-scaling**: HPA enabled (CPU/Memory based)

## Configuration Management

### ConfigMaps
- **nginx-config**: Nginx configuration from `../configs/nginx.conf`
- **app-config**: Environment-specific application settings

### Environment Variables
Each environment has specific configuration:
- `ENV`: Environment name (development, staging, production)
- `LOG_LEVEL`: Logging level (debug, info, warn)
- `DB_NAME`: Database name per environment
- `API_BASE_URL`: Environment-specific API URL

## Monitoring and Scaling

### Production Auto-scaling
- **Link Service**: 3-10 replicas
- **Redirect Service**: 5-20 replicas (highest traffic)
- **Stats Service**: 2-8 replicas
- **Notification Service**: 2-6 replicas

### Metrics Thresholds
- **CPU**: Scale at 70% utilization
- **Memory**: Scale at 80% utilization

## Common Commands

```bash
# View generated manifests (dry-run)
kubectl kustomize k8s/overlays/dev/

# Apply and watch rollout
kubectl apply -k k8s/overlays/dev/ && kubectl rollout status deployment -n url-shortener-dev

# Delete environment
kubectl delete -k k8s/overlays/dev/

# Update base configuration and apply
kubectl apply -k k8s/

# Check all resources in namespace
kubectl get all -n url-shortener-dev

# View logs for specific service
kubectl logs -f deployment/dev-link-service-v1 -n url-shortener-dev

# Scale manually (override kustomize)
kubectl scale deployment dev-link-service-v1 --replicas=3 -n url-shortener-dev
```

## Customization

### Adding New Environment
1. Create new overlay directory: `k8s/overlays/your-env/`
2. Create `kustomization.yaml` with environment-specific settings
3. Add patches for replicas, resources, and configuration
4. Apply: `kubectl apply -k k8s/overlays/your-env/`

### Modifying Base Configuration
1. Edit base files in `k8s/` directory
2. Update `k8s/kustomization.yaml` if needed
3. Test with overlays: `kubectl kustomize k8s/overlays/dev/`
4. Apply changes: `kubectl apply -k k8s/overlays/dev/`

## Troubleshooting

### Common Issues
1. **ConfigMap not found**: Ensure nginx.conf exists in configs/ directory
2. **Image pull errors**: Check image tags in kustomization.yaml
3. **Resource limits**: Adjust memory/CPU limits in resource patches
4. **Service connectivity**: Verify service names and ports in base manifests

### Debug Commands
```bash
# Check events
kubectl get events -n url-shortener-dev --sort-by='.lastTimestamp'

# Describe problematic pods
kubectl describe pod <pod-name> -n url-shortener-dev

# Check resource usage
kubectl top pods -n url-shortener-dev
kubectl top nodes

# View full configuration
kubectl kustomize k8s/overlays/dev/ > debug-manifest.yaml
```

## Security Considerations

- Use secrets for sensitive data (database passwords, API keys)
- Apply network policies for service isolation
- Enable RBAC for service accounts
- Regular security updates for base images
- Monitor and audit cluster access

## Best Practices

1. **Version Control**: Tag images with specific versions in production
2. **Resource Management**: Set appropriate requests and limits
3. **Health Checks**: Ensure readiness and liveness probes are configured
4. **Monitoring**: Set up proper logging and metrics collection
5. **Backup**: Regular database backups for persistent data
6. **Testing**: Test overlays in lower environments before production
