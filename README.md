Node.js Application Deployment using Docker & Kubernetes

This project demonstrates how to containerize a simple Node.js application using Docker, and deploy it to a Kubernetes cluster using Deployment and Service YAML manifests.

The setup includes:

A Dockerfile for building the Node.js application image

Kubernetes Deployment and Service YAMLs

Steps to deploy, monitor, and access the application in Kubernetes

📁 Project Structure
.
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── src/
│   ├── app.js
│   └── package.json
└── README.md

• Prerequisites

Ensure the following are installed:
Node.js & npm
Docker Kubernetes cluster (Minikube, Kind, EKS, GKE, AKS, etc.)
kubectl CLI

1. Docker Setup
Create the Dockerfile

• The Dockerfile defines how your Node.js app is packaged into a container image.

FROM node:latest
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]

• Build the Docker Image
docker build -t nodejs-app .

• Run the App Locally (optional)
docker run -d -p 3000:3000 nodejs-app

2. Kubernetes Deployment
• Create deployment.yaml: Defines replicas, container image, port, and environment variables if required.

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodejs-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nodejs-app
  template:
    metadata:
      labels:
        app: nodejs-app
    spec:
      containers:
      - name: nodejs-app
        image: nodejs-app:latest
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 3000

• Create service.yaml: Exposes the Node.js app inside or outside the cluster.

apiVersion: v1
kind: Service
metadata:
  name: nodejs-service
spec:
  selector:
    app: nodejs-app
  ports:
    - protocol: TCP
      port: 3000
      targetPort: 3000
  type: NodePort

3. Deploy to Kubernetes

• Apply the manifests:
- kubectl apply -f deployment.yaml
- kubectl apply -f service.yaml

4. Verify Deployment

• Check pods running:
- kubectl get pods


• Check the deployment status:
- kubectl get deployments


• Check the service:
- kubectl get service nodejs-service


• If using Minikube, get the service URL:
- minikube service nodejs-service

5. Access the Application

• Once deployed, you can access the app:

• If using NodePort:
- http://<NODE_IP>:<NODE_PORT>


Example:

http://localhost:30080

6. Clean Up Resources

• To delete all Kubernetes objects:
- kubectl delete -f deployment.yaml
- kubectl delete -f service.yaml

📌 Features Demonstrated

Node.js app containerization using Docker
Kubernetes Deployment for replication & rollout management
Kubernetes Service for networking & traffic exposure
Docker image building & running
Cluster monitoring using kubectl commands

e to Docker Hub / ECR / GCR

Implement Horizontal Pod Autoscaler
