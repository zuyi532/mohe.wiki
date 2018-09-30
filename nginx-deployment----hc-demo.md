---
apiVersion: v1
kind: Namespace
metadata:
  name: dbservice

apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: dbservice
  name: db1-deployment
  labels:
    app: db
spec:
  replicas: 5
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
        canal.network: db1
    spec:
      nodeName: k8s-node1
      containers:
      - name: nginx
        image: nginx:1.14.0
        ports:
        - containerPort: 80