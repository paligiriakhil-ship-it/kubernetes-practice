# Kubernetes Practice

## Concepts Covered

Pods

ReplicaSets

Deployments

Services

Namespaces

Ingress

Secrets

ConfigMaps

Volumes

Persistent Volumes

---

## Commands

```bash
kubectl get pods

kubectl get deployments

kubectl get svc

kubectl apply -f deployment.yaml

kubectl delete pod podname

kubectl describe pod podname
```

---

## Sample Deployment

```yaml
apiVersion: apps/v1

kind: Deployment

metadata:
  name: webapp

spec:
  replicas: 2

  selector:
    matchLabels:
      app: webapp

  template:

    metadata:
      labels:
        app: webapp

    spec:

      containers:

      - name: webapp

        image: nginx

        ports:

        - containerPort: 80
```

---

## Future Work

Ingress Controller

Helm

Monitoring

Autoscaling
