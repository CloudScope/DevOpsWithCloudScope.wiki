
### **What is a Canary Deployment?**
A **Canary Deployment** is a release strategy where new software versions are deployed incrementally to a small subset of users or servers before being rolled out to the entire infrastructure. This allows for real-time testing in a production environment, enabling monitoring of the release’s performance and the ability to easily rollback if necessary.

#### Example Scenario:
Consider an e-commerce website that wants to deploy a new feature allowing users to submit product reviews. The team uses a Canary Deployment strategy to:

1. Deploy the new version on a small set of servers, routing only a small percentage of user traffic to it.
2. Monitor the behavior of the new version, focusing on performance, stability, and user feedback.
3. Gradually increase traffic to the new version if it performs well.
4. Rollback quickly if any issues arise to minimize the impact on users.

---

### **How to Use Canary Deployment in Kubernetes**
1. **Define Deployment Strategy**:
   - Create a Kubernetes Deployment manifest for both the stable and canary versions, specifying the number of replicas and other deployment settings.
2. **Implement Traffic Splitting**:
   - Use a service mesh like **Istio** or an **Ingress controller** to split traffic between the stable and canary deployments, often using weighted routing.
3. **Monitor Metrics**:
   - Set up monitoring tools to collect performance, resource usage, and behavior data for both versions of the application.
4. **Gradually Increase Traffic**:
   - Start by routing a small percentage of traffic (e.g., 5% or 10%) to the canary version. Gradually increase the traffic as performance improves.
5. **Evaluate and Iterate**:
   - Analyze the metrics and user feedback to evaluate the performance of the canary deployment. Adjust the traffic distribution accordingly.
6. **Rollback or Promotion**:
   - If issues are detected, rollback the canary deployment. If the canary deployment performs well, promote it to the stable version.
7. **Cleanup and Repeat**:
   - After completing or rolling back the deployment, clean up unused resources and repeat for future updates.

---

### **Kubernetes Request Flow in Canary Deployment**
In a Canary deployment, **selectors** and **labels** are used to differentiate between stable and canary versions.

1. **Deployment**: Use labels and selectors to distinguish between the stable and canary versions of your application.
2. **Service**: A Kubernetes Service abstracts pod addresses and routes traffic based on the defined rules.
3. **Ingress**: Configure the Ingress resource to direct traffic to the canary or stable deployments based on set criteria (e.g., path, hostname).

#### Example Configuration:

- **Stable Deployment**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
      version: stable
  template:
    metadata:
      labels:
        app: my-app
        version: stable
    spec:
      containers:
        - name: my-app-container
          image: my-app:stable
          ports:
            - containerPort: 8080
```

- **Service Configuration**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

- **Ingress Configuration**:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
spec:
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app-service
                port:
                  number: 80
```

---

### **Canary Deployment Example in Kubernetes**
To set up a canary deployment, create a new deployment and service object for the canary version:

1. **Canary Deployment**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app-canary-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app-canary
  template:
    metadata:
      labels:
        app: my-app-canary
    spec:
      containers:
      - name: my-app-container
        image: my-app:canary
        ports:
        - containerPort: 8080
```

2. **Canary Service**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-canary-service
spec:
  selector:
    app: my-app-canary
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

3. **Ingress for Canary**:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: canary-ingress
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "20"
spec:
  rules:
    - host: example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app-canary-service
                port:
                  number: 80
```
