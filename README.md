# Kubernetes Web App with MongoDB on Azure AKS

This project deploys a demo web application with MongoDB using:
- Kubernetes Deployments
- Services
- ConfigMap
- Secrets

Based on Kubernetes tutorial. (https://www.youtube.com/watch?v=s_o8dwzRlu4&t=2s)

## Deployment Steps

1. Create AKS cluster
2. Create secret (not in repo)
3. Apply YAML files
4. Access app via LoadBalancer IP

## Commands Used

kubectl get all -n k8s-demo
kubectl get pods -n k8s-demo
kubectl get configmap -n k8s-demo
kubectl get secret -n k8s-demo
kubectl describe service webapp-service -n k8s-demo
kubectl describe pod <pod-name> -n k8s-demo
