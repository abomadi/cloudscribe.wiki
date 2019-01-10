### Prepair CloudScribe Docker Images

1. clone this repo and build your cloudscribe docker image 
**sudo docker build . -t {cloudscribeImageName}:{tag}**
2. push your docker image to your registry image, here i am using docker hub
**sudo docker push {cloudscribeImageName}:{tag}**

### Cloudscribe secret to setup connection string with PostgreSql
Using secret in kube to save sensitive data the is going to be used by Kube Pods

**kubectl create secret generic cloudscribe-secret --from-literal=csConnectionString="Server=postgres;Port=5432;User Id=admin;Password=admin;Database=cloudscribedb;"**

here we are using the same credentials we used before to setup PostgreSql in config map, after that we will pass this value to our cloudscribe deployment image environment variable

### Cloudscribe Deployment

Now we will define cloudscribe deployment to get it's connection string from our secret file, also it will create 2 replicas and pull the image that i have pushed in previous steps

File: cloudscribe-deployment.yaml
```
--- 
apiVersion: extensions/v1beta1
kind: Deployment
metadata: 
  name: cloudscribe
spec: 
  replicas: 1
  revisionHistoryLimit: 2
  template: 
    metadata: 
      labels: 
        app: cloudscribe
    spec: 
      containers: 
        - 
          env: 
            - 
              name: CONNECTIONSTRINGS__ENTITYFRAMEWORKCONNECTION
              valueFrom: 
                secretKeyRef: 
                  key: csConnectionString
                  name: cloudscribe-secret
          image: "abomadi/cloudscribe:latest"
          imagePullPolicy: Always
          name: cloudscribe
          ports: 
            - 
              containerPort: 80
      terminationGracePeriodSeconds: 60
```
kubectl create -f cloudscribe-deployment.yaml

### Cloudscribe Service

Now let's create our cloudscribe service that will expose it's port to be accessible

File: cloudscribe-service.yaml
```
---
apiVersion: v1
kind: Service
metadata:
  name: cloudscribe
  labels:
    name: cloudscribe
spec:
  ports:
    - port: 80
      targetPort: 80
  selector:
    app: cloudscribe
  type: LoadBalancer
```
kubectl create -f cloudscribe-service.yaml

Now you are ready to browse cloudscribe on your node / balancer ip

### Cloudscribe Ingress Rule
This is only required if you have ingress controller installed 

File: cloudscribe-ingress.yaml 
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: cloudscribe-ingress
spec:
  rules:
  - host: www.yourdomain.com
    http:
      paths:
      - backend:
          serviceName: cloudscribe
          servicePort: 80
```
kubectl create -f cloudscribe-ingress.yaml 

You are ready to browse to www.yourdomain.com to launch deployed cloudscribe kube hosting :)