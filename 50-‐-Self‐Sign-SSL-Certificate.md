### **1. Install OpenSSL**
Ensure OpenSSL is installed on your system:
- **Ubuntu/Debian**:
  ```bash
  sudo apt install openssl
  ```
- **RHEL/CentOS**:
  ```bash
  sudo yum install openssl
  ```
- **macOS**:
  ```bash
  brew install openssl
  ```

---

### **2. Create a Self-Signed Certificate Authority (CA)**

#### **a. Generate the Private Key for the CA**
```bash
openssl genrsa -out my-ca.key 2048

Ex: openssl genrsa -out yobytech-infra.com.ca.key 2048
```

#### **b. Create the Root CA Certificate**
```bash
openssl req -x509 -new -nodes -key my-ca.key -sha256 -days 3650 -out my-ca.crt -subj "/C=US/ST=State/L=City/O=MyOrg/OU=MyUnit/CN=MyRootCA"

Ex: openssl req -new -x509 -key yobytech-infra.com.ca.key -out yobytech-infra.com.ca.crt -days 3650 -subj "/C=IN/ST=ODISHA/O=YOBYTECH/OU=IT/CN=yobytech-infra.com/emailAddress=contact@yobytech.com"
```
If we didn't pass -sub in above command and used below command, then we need to pass sub manually like below.

```bash
$ openssl req -new -x509 -key yobytech-infra.com.ca.key -out yobytech-infra.com.ca.crt -days 3650
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:IN
State or Province Name (full name) [Some-State]:ODISHA
Locality Name (eg, city) []:BBSR
Organization Name (eg, company) [Internet Widgits Pty Ltd]:YOBYTECH
Organizational Unit Name (eg, section) []:IT
Common Name (e.g. server FQDN or YOUR name) []:yobytech-infra.com
Email Address []:contact@yobytech.com
```

- The `my-ca.crt` is your self-signed root certificate, valid for 10 years (`-days 3650`).

---

### **3. Create a Private Key and CSR for the Server**

#### **a. Generate the Server Private Key**
```bash
openssl genrsa -out my-server.key 2048
```

#### **b. Create a Certificate Signing Request (CSR)**
```bash
openssl req -new -key my-server.key -out my-server.csr -subj "/C=US/ST=State/L=City/O=MyOrg/OU=MyUnit/CN=myserver.example.com"
```
```bash
openssl req -new -newkey rsa:2048 -nodes -keyout grafana.yobytech.com.key -out grafana.yobytech.com.csr -days 3650 -subj "/C=IN/ST=ODISHA/O=YOBYTECH/OU=IT/CN=grafana.yobytech.com/emailAddress=contact@yobytech.com"
```
- Replace `myserver.example.com` with your server’s hostname or domain name.

---

### **4. Sign the Server CSR with Your CA**

Sign the CSR using your CA to generate the server certificate:
```bash
openssl x509 -req -in my-server.csr -CA my-ca.crt -CAkey my-ca.key -CAcreateserial -out my-server.crt -days 365 -sha256

Ex: openssl x509 -req -in grafana.yobytech.com.csr -CA yobytech-infra.com.ca.crt -CAkey yobytech-infra.com.ca.key -CAcreateserial -days 3650 -out grafana.yobytech.com.crt
```

- `my-server.crt` is the server certificate signed by your CA, valid for 1 year (`-days 365`).
- `my-ca.srl` is the CA's serial number file.

---

### **5. Verify the Server Certificate**
Check the certificate details:
```bash
openssl x509 -in my-server.crt -text -noout
```

Verify the certificate against the CA:
```bash
openssl verify -CAfile my-ca.crt my-server.crt
```

---

### **6. Configure Nginx to Use the SSL Certificate**

#### **a. Place the Certificates and Key**
Copy the files to a directory accessible by Nginx, e.g., `/etc/nginx/ssl/`:
```bash
sudo mkdir -p /etc/nginx/ssl/
sudo cp my-server.crt my-server.key my-ca.crt /etc/nginx/ssl/
```

#### **b. Update the Nginx Configuration**
Edit your Nginx configuration file (e.g., `/etc/nginx/sites-available/default` or `/etc/nginx/nginx.conf`) and add the following block:
```nginx
server {
    listen 443 ssl;
    server_name myserver.example.com;

    ssl_certificate /etc/nginx/ssl/my-server.crt;
    ssl_certificate_key /etc/nginx/ssl/my-server.key;
    ssl_trusted_certificate /etc/nginx/ssl/my-ca.crt;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

#### **c. Test and Reload Nginx**
1. Test the Nginx configuration:
   ```bash
   sudo nginx -t
   ```

2. Reload Nginx:
   ```bash
   sudo systemctl reload nginx
   ```

---

### **7. Access the Website**
Open your browser and navigate to `https://myserver.example.com`. Since the certificate is self-signed, you may see a warning about the certificate not being trusted.

```bash
curl --cacert ca.crt https://domain_name
```

---

### **8. Trust the CA Certificate (Optional)**
To avoid browser warnings, add the `my-ca.crt` to your trusted certificate store:

- **Linux**: Copy `my-ca.crt` to `/usr/local/share/ca-certificates/` and update the CA store:
  ```bash
  sudo cp my-ca.crt /usr/local/share/ca-certificates/
  sudo update-ca-certificates
  ```

- **macOS**: Use Keychain Access to import and trust the CA certificate.

- **Windows**: Use the Certificate Manager to import and trust the CA certificate.

---

### **Files Created**
- **`my-ca.key`**: Private key for the CA.
- **`my-ca.crt`**: Self-signed root CA certificate.
- **`my-server.key`**: Server private key.
- **`my-server.csr`**: Server certificate signing request.
- **`my-server.crt`**: Server SSL certificate signed by the CA.
---

***Important***
The issue occurs because the application or `curl` expects the full certificate chain to validate the server's SSL certificate. Here’s how to diagnose and resolve the issue:

---

### **1. Understand the Issue**
- **Why the Server Certificate Works:**  
  Passing the server certificate (`--cacert my-server.crt`) works because the certificate directly matches the server’s identity, bypassing intermediate validation.

- **Why the Root Certificate Fails:**  
  The root certificate alone cannot validate the server certificate unless the full chain (intermediate + root) is presented by the server or passed to `curl`.

---

### **2. Verify the Server's Certificate Chain**
Check what the server is presenting:
```bash
openssl s_client -connect <server>:443 -showcerts
```

- Look for the certificates displayed. Ideally, the server should present:
  1. The server certificate.
  2. The intermediate certificate(s).
  3. Optionally, the root certificate.

If the intermediate certificate is missing, the validation will fail unless explicitly provided by the client.

---

### **3. Resolve the Issue**

#### **Option 1: Provide the Full Chain**
- Combine the **intermediate** and **root** certificates into a single file:
  ```bash
  cat intermediateCA.crt rootCA.crt > chain.crt
  ```
- Use this file as the `--cacert`:
  ```bash
  curl --cacert chain.crt https://<server>
  ```

#### **Option 2: Fix the Server Configuration**
Ensure the server is configured to serve the full certificate chain, including the intermediate certificates. For example:
- **Nginx Configuration:**
  ```nginx
  ssl_certificate /path/to/fullchain.crt;  # Includes server + intermediate(s)
  ssl_certificate_key /path/to/my-server.key;
  ```
  The `fullchain.crt` should contain:
  ```bash
  cat my-server.crt intermediateCA.crt > fullchain.crt
  ```

- **Apache Configuration:**
  ```apache
  SSLCertificateFile /path/to/my-server.crt
  SSLCertificateChainFile /path/to/intermediateCA.crt
  SSLCertificateKeyFile /path/to/my-server.key
  ```

---

### **4. Test Again**
After updating the certificates or server configuration, verify with `curl`:
```bash
curl --cacert rootCA.crt https://<server>
```

If the server is configured correctly, the root certificate should work without needing the intermediate certificates explicitly on the client side.

---

### **5. Troubleshooting**

If issues persist:
- **Debug Certificate Validation**:
  Use `curl -v` for verbose output:
  ```bash
  curl --cacert rootCA.crt -v https://<server>
  ```

- **Check the CA Path**:
  If using `--capath`, ensure the directory contains all necessary CA certificates, and they are hashed using:
  ```bash
  c_rehash /path/to/ca-directory
  ```

By ensuring the server delivers the correct chain and `curl` has access to the full certificate chain, the issue should be resolved.