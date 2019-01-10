### PostgreSQL Config Map
We will be using config maps for storing PostgreSQL information. Here, we are using the database, user and password in the config map which will be used by the PostgreSQL pod in the deployment template.
File: pstgsql-config.yaml

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
  labels:
    app: postgres
data:
  POSTGRES_DB: cloudscribedb
  POSTGRES_USER: admin
  POSTGRES_PASSWORD: admin
```

**kubectl create -f pstgsql-config.yaml**

### Persistent Storage Volume

To save the data, we will be using Persistent volumes and persistent volume claim resource within Kubernetes to store the data on persistent storages.

Here, we are using local directory/path as Persistent storage resource (/mnt/data)

File: postgres-persistance.yaml
```
kind: PersistentVolume
apiVersion: v1
metadata:
  name: postgres-pv-volume
  labels:
    type: local
    app: postgres
spec:
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteMany
  hostPath:
    path: "/mnt/data"
---
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: postgres-pv-claim
  labels:
    app: postgres
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
```

**kubectl create -f postgres-persistance.yaml**

### PostgreSQL Deployment

PostgreSQL manifest for deployment of PostgreSQL container uses PostgreSQL 10.6 Alpine image. It is using PostgreSQL configuration like username, password, database name from the configmap that we created earlier. It also mounts the volume created from the persistent volumes and claims to make PostgreSQL container’s data persists.

File:pstgsql-deployment.yaml
```
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:10.6-alpine
          imagePullPolicy: "IfNotPresent"
          ports:
            - containerPort: 5432
          envFrom:
            - configMapRef:
                name: postgres-config
          volumeMounts:
            - mountPath: /var/lib/postgresql/data
              name: postgredb
      volumes:
        - name: postgredb
          persistentVolumeClaim:
            claimName: postgres-pv-claim
```

**kubectl create -f pstgsql-deployment.yaml**


### PostgreSQL Service
To access postgresql pods we have to create a service and open it's port using NodePort type, this way we will be communicating with service instead of pods and service will communicate with pods.

File:pstgsql-service-nodeport.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: postgres
  labels:
    app: postgres
spec:
  type: NodePort
  ports:
   - port: 5432
  selector:
   app: postgres
```
**kubectl create -f pstgsql-service-nodeport.yaml**

Now we have finished deploying PostgreSql on Kube, let's move to deploy Cloudscribe

Next: [Setup and Deploy Cloudscribe](https://github.com/abomadi/cloudscribe/wiki/Setup-and-Deploy-Cloudscribe)