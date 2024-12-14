### ***Kubernetes Authentication***

Type:
A. Client Certificate
B. Service Account Token
C. OpenID Connect

### A. ***Client Certificate***
### 1. **Create a private key for `dev-user`**
Run the following command to generate a private key:
```bash
openssl genrsa -out dev-user.key 2048
```

---

### 2. **Create a Certificate Signing Request (CSR)**
Use the private key to generate a CSR. Replace `dev-user` with the desired CN (Common Name) and O (Organization) as appropriate for your Kubernetes setup:
```bash
openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=dev-group"
```

- **CN (Common Name):** The username for the certificate (e.g., `dev-user`).
- **O (Organization):** The group the user belongs to (e.g., `dev-group`).

We can use below command for generate private key and CSR both.

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout dev-user.key -out dev-user.csr -subj "/C=US/ST=CA/O=Organaization/OU=IT/CN=dev-user"
```
---

### 3. **Sign the CSR with the Kubernetes CA**
The Kubernetes CA certificate and key are typically located in `/etc/kubernetes/pki/` or a similar directory on your cluster's control plane node. Use these files to sign the CSR.

```bash
openssl x509 -req -in dev-user.csr -CA /etc/kubernetes/pki/ca.crt -CAkey /etc/kubernetes/pki/ca.key -CAcreateserial -out dev-user.crt -days 365 -extensions v3_req
```

- Replace `/etc/kubernetes/pki/ca.crt` and `/etc/kubernetes/pki/ca.key` with the actual paths to your Kubernetes CA certificate and key.
- `-days 365` specifies the validity period of the certificate.

Also we can use kubectl for signing CSR.

```bash
CSR_CONTENT=$(cat dev-user.csr | base64	tr --d '\n')

vi csr.yaml

apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: dev-user-csr
spec:
  request: ${CSR_CONTENT} //Replace with CSR_CONTENT
  signerName: kubernetes.io/kube-apiserver-client
  usages:
  - client auth

kubectl apply -f csr.yaml

kubectl certificate approve dev-user-csr // This will approve the CSR
```


---

### 4. **Verify the Generated Certificate**
Check the details of the generated certificate to confirm:
```bash
openssl x509 -in dev-user.crt -text -noout
```
if we are using kubectl to signing CSR, below command to get crt.

```bash
kubectl get csr dev-user-csr -o jsonpath=’{.status.certificate}’ | base64 -–decode > dev-user.crt
```
---

### 5. **Use the Certificate in Kubernetes**
To use the generated certificate with `kubectl`, create or update a kubeconfig file. Add the `dev-user` credentials:

```bash
kubectl config set-credentials dev-user --client-certificate=dev-user.crt --client-key=dev-user.key

kubectl config set-context dev-context --cluster=<CLUSTER_NAME> --user=dev-user

kubectl config use-context dev-context
```

Replace `<CLUSTER_NAME>` with your cluster's name as specified in your kubeconfig.

Ref: [Youtube](https://www.youtube.com/watch?v=84j25sAUohA)
---