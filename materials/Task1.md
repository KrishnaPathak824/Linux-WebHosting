# Assignment 7

## Nginx load balancer with weighted distribution among backend servers

**Lab Setup**

1. Fedora Server VM in VMware Workstation with Bridged type connection

![alt text](Img.png)

2. Installed nginx in the VM.

![alt text](image.png)

### Serving the frontend (static build) from /

1. Adjusted errors and .env file in the frontend.

2. Built the frontend using yarn build.

3. The dist folder which was created after the build is moved to /var/www/frontend

# To serve both the backends through any other directory, Run two instances A & B of each backend server & route it through nginx through two specific location or routes. Assign specific weight to each instance of the server within the backend Server A has a weight of 2 Server B has a weight of 1 e.g: Route /api should have two running backends of the same application & another Route /admin should have two running backends of the same application. Each of these should be load balanced.

1. Created `sites-enabled` and `sites-available` inside \etc\nginx

![alt text](image-1.png)

2. Started nginix service in the VM and also enabled it.

![alt text](image-2.png)

3. Created a `blog-app.conf` file in `sites-available` directory and

![alt text](image-5.png)

![alt text](image-7.png)

![alt text](image-8.png)

![alt text](image-9.png)

![alt text](image-10.png)

Create a shell script inside the code directory of the file where the backend directories are present to start the two different backend in two different ports from one VM.

![alt text](image-11.png)

![alt text](image-12.png)

![alt text](image-13.png)

![alt text](image-14.png)

# Configure Nginx to handle both HTTP and HTTPS traffic (http redirected to https)

![alt text](image-15.png)

1. Created self-signed SSL certificate for the domain myapplication.com

![alt text](image-16.png)

2. Generated certificate signing request and also a private key for the domain is also generated.

![alt text](image-17.png)

3. `openssl x509` command is used to self-sign a certificate request with certificate authority and certificate authority private

![alt text](image-18.png)

4. The CA certificate and the self-signed certificated is incorporated together to SSL certificate.

![alt text](image-20.png)

![alt text](image-21.png)

![alt text](image-22.png)

![alt text](image-23.png)

//

![alt text](image-24.png)

![alt text](image-25.png)

![alt text](image-26.png)

Added an api url to the .env as the request would be https and removed the hardencoded localhost url in the frontend code.

![alt text](image-27.png)
