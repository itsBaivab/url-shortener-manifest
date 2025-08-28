# URL Shortener - Kubernetes Deployment

This directory contains simplified Kubernetes manifests for deploying the URL Shortener microservices application.

## 🚀 Quick Deployment

### Prerequisites
- Kubernetes cluster (local or cloud)
- `kubectl` configured to access your cluster
- Kustomize (built into kubectl)

### Deploy Everything
```bash
# From the project root
kubectl apply -k k8s/

# Or use the convenience script
./deploy-k8s-simple.sh
```

### Clean Up
```bash
# Delete everything
kubectl delete namespace url-shortener

# Or use the convenience script
./cleanup-k8s.sh
```

## 📋 What Gets Deployed

- **Namespace**: `url-shortener`
- **Database**: PostgreSQL with persistent storage
- **Message Queue**: RabbitMQ  
- **API Gateway**: Nginx (LoadBalancer service)
- **Microservices**:
  - Link Service (URL creation/deletion)
  - Redirect Service (URL redirection)
  - Stats Service (Analytics)
  - Notification Service (Slack integration)
- **Frontend**: Static web application

## 🌐 Access Points

After deployment, get the external IP:
```bash
kubectl get service nginx-gateway -n url-shortener
```

- **Frontend**: `http://<EXTERNAL-IP>/`
- **API**: `http://<EXTERNAL-IP>/api/`

## 🔧 Configuration

The deployment uses:
- **Environment**: Development settings
- **Replicas**: 1 pod per service (suitable for dev/testing)
- **Resources**: Basic limits appropriate for small clusters
- **Storage**: EmptyDir for PostgreSQL (data will be lost on pod restart)

## 📊 Monitoring

Check deployment status:
```bash
kubectl get all -n url-shortener
```

View logs:
```bash
kubectl logs -f deployment/link-service -n url-shortener
kubectl logs -f deployment/redirect-service -n url-shortener
kubectl logs -f deployment/stats-service -n url-shortener
kubectl logs -f deployment/notification-service -n url-shortener
```

## 🏗️ Architecture

```
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐
│  Frontend   │    │    Nginx     │    │   PostgreSQL    │
│   (3000)    │◄──►│   Gateway    │◄──►│     (5432)      │
└─────────────┘    │ (LoadBalancer│    └─────────────────┘
                   └──────────────┘              ▲
                          │                      │
                          ▼                      │
          ┌─────────────────────────────────────┐ │
          │         Microservices              │ │
          │  ┌─────────────────────────────┐   │ │
          │  │ Link Service    (8001)      │◄──┘ │
          │  │ Redirect Service (8002)     │◄────┘
          │  │ Stats Service   (8003)      │◄────┘
          │  │ Notification Service (8004) │     │
          │  └─────────────────────────────┘     │
          └─────────────────────────────────────┘
                          │
                          ▼
                   ┌──────────────┐
                   │   RabbitMQ   │
                   │    (5672)    │
                   └──────────────┘
```

## 🔧 Customization

To modify the deployment:

1. **Change replicas**: Edit `replicas` section in `kustomization.yaml`
2. **Update images**: Edit `images` section in `kustomization.yaml`  
3. **Modify config**: Edit `configMapGenerator` section in `kustomization.yaml`
4. **Resource limits**: Edit individual service YAML files in `base/`

## ⚠️ Production Notes

This simplified deployment is great for development and testing. For production:

- Use persistent volumes for PostgreSQL
- Implement proper secrets management
- Add resource limits and requests
- Configure HPA (Horizontal Pod Autoscaler)
- Set up monitoring and logging
- Use ingress instead of LoadBalancer
- Implement backup strategies
