# Assignment 7

---

## Nginx load balancer with weighted distribution among backend servers

**This assignment demonstrates how to use Nginx as a load balancer to effectively distribute traffic between multiple backend servers and serve a static frontend application over HTTPS.**

---

**Lab Setup**

1. Fedora Server VM in VMware Workstation with Bridged type connection

![alt text](Img.png)

2. Installed nginx in the VM.

![alt text](image.png)

---

### Serving the frontend (static build) from /

---

1. Adjusted errors and .env file in the frontend.

Added an api url to the .env as the request would be https and removed the hardencoded localhost url in the frontend code.

![alt text](image-27.png)

2. Built the frontend using `yarn build`.

3. The dist folder which was created after the build is moved to /var/www/frontend

![alt text](image-30.png)

---

# To serve both the backends through any other directory, Run two instances A & B of each backend server & route it through nginx through two specific location or routes. Assign specific weight to each instance of the server within the backend Server A has a weight of 2 Server B has a weight of 1 e.g: Route /api should have two running backends of the same application & another Route /admin should have two running backends of the same application. Each of these should be load balanced.

---

1. Started nginix service in the VM and also enabled it.

![alt text](image-2.png)

2. Created `sites-enabled` and `sites-available` inside \etc\nginx

![alt text](image-1.png)

3. Created a `blog-app.conf` file in `sites-available` directory and created soft-link with `sites-enabled`.

![alt text](image-29.png)
![alt text](image-7.png)

- The `conf` file consist of upstream blocks that defines the load balancing for the API requests.
  It consist of two backend with two different domains for loadbalancing.
  Each upstream block has their own weights that determines the propotion of request they handle.

![alt text](image-24.png)

- The http block redirects all HTTP traffic (port 80) to HTTPS (port 443) with a 301 permanent redirect.

![alt text](image-25.png)

- The https block secures the traffic of the API requests and serves thestatic content.

![alt text](image-26.png)

- The `nginx.conf` file was updated and the configurations were included.

![alt text](image-8.png)

- `include /etc/nginx/conf.d/*.conf` includes additional configuration files from the conf.d directory.

- `include /etc/nginx/sites-enabled/*` includes the configurations from the sites-enabled directory.

4. Created a shell script inside the code directory of the file where the backend directories are present to start the two different backend in two different ports from one VM.

![alt text](image-11.png)

![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

The application was running on http

5. Even when the each backend server(server failure) was removed from the script the application was running smoothly.

![alt text](image-31.png)

**Passive health checks was be done by `max_fails=3 fail_timeout=10s` in nginx which is included in the upstream block**

---

# Configure Nginx to handle both HTTP and HTTPS traffic (http redirected to https)

1. Created self-signed SSL certificate for the domain myapplication.com

![alt text](image-16.png)

2. Generated certificate signing request and also a private key for the domain is also generated.

![alt text](image-17.png)

3. `openssl x509` command is used to self-sign a certificate request with certificate authority and certificate authority private

![alt text](image-18.png)

4. The CA certificate and the self-signed certificated is incorporated together to SSL certificate.

![alt text](image-20.png)

5. The SSL certificate and its key's path was added to the `.conf` file.

![alt text](image-28.png)

---

### Things to remember:

1. The host files of the windows is used to map the local domain to local IP addresses.

![alt text](image-21.png)

2. The IP address of the VM is mapped to the domain names.

![alt text](image-22.png)

3. The firewall-cmd was updated to add services of http and https to allow it through the firewall.

![alt text](image-15.png)

- This command allowed to add http service through port 80 permanently.

![alt text](image-23.png)

- This command allowed to add https service through port 443 permanently.

---

Finally, the application was running in https with application.com.

![alt text](image-32.png)

---
