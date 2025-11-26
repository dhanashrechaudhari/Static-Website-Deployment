# Deploying Static Website on AWS EC2 using nginx Webserver 
## Introduction
The project is about the **Food Static Website** which is designed for the restraunt or Food business.The website provides an engaging user experience with multiple sections including home, about, menu, booking, features, team, and contact.In this project, we learned how to deploy a static website on Ubuntu using popular web servers such as Apache (apache2) and Nginx.

![Website](picture/s11.png)


---

## Features
- **Ubuntu Server Setup** - Deployed on an AWS EC2 instance running Ubuntu.
- **Web Server Flexibility** - Configured and Tested with Nginx.
- **Secure Remote Access** - Connected to server using **SSH** and `.pem` key authentication. 
- **File Transfer** – Used **SCP (Secure Copy)** to upload website files from local machine to server.  
- **Nginx Configuration** – Configured Nginx to serve static files from `/var/www/html/`.  
- **Public Accessibility** – Website made available globally through the EC2 instance’s public IP.  
---

## Prerequisites
Before Deploying the Static Websites you must have:

1. An AWS account 
2. EC2 Instance (**Ubuntu**)
3. Security Groups Configured 
- Port 22 (SSH) 
- Port 80 (http)
4. SSH key pair
5. A static Website File ready for Deployment.
---

## Deployment Steps
### Step 1 : Download the html css Static Website from browser.
 ![Download-website](picture/s2.png)

 ### Step 2 : Extract the folder
 ![cut-paste](picture/s14.png)

 ### Step 3 : Cut that folder and paste in ssh-key folder in simple formats (Not in Zip format).
 ![Download-website](picture/s3.png)

 ### Step 4 : Lauch EC2 Instance
 1. Give suitable name to the Instance.
 2. Select AMI - **Ubuntu**.
 3. Select instance type - **t3-micro**.
 4. Select SSH key pair if have or create a new key pair.
 5. Select Existing Security group allowing SSH traffic (**port22**) and HTTP traffic (**port 80**).
 6. Click on Launch Instance.

 ![Launch-instance](picture/s1.png)
 

 ### Step 5 : Copying Static Website file from Local Machine to EC2 Server (**ubuntu**)

 

```bash
 scp -i "<private-key/>" -r  <folder_name/> ubuntu@public_IP:/home/ubuntu/ 
 # to copy the folder from local machine to EC2
 ```
 ![copy](picture/s4.png)

### Step 6 : Connect to the EC2 Instance using SSH key 
![ssh](picture/s15.png)

1. Go to the SSH key folder and open Git Bash

2. Copy the SSH command Run connect to the EC2 instance.

![ssh](picture/s5.png)

### Step 7 : Install the nginx Web Server
1. Updates the package list to ensure you get the latest versions of software 
``` bash
sudo apt update
```
![update](picture/s6.png)

2. Install the nginx web server
```bash 
sudo apt install nginx -y
```
![ssh](picture/s7.png)

### Step 8 : Start, enables and check the status of web Server.
1.  Starts the Nginx service immediately.
2.  Enables Nginx to automatically start on every system boot.
3. Check Status of the Web Server
```bash
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```
![start](picture/s8.png)'

### Step 9 : Copy the Website folder to nginx default directory.
```bash
# navigate to default path
sudo cp -r website_folder/* /var/www/html/
```
```bash 
# Lists the files and directories in the current location, allowing you to confirm that the website files have been copied properly to /var/www/html/.
ls
```
![directory](picture/s9.png)'

### Step 10 : Restarts the nginx service to apply any new changes (like updated website files).

```bash
sudo systemctl restart nginx
```
![restart](picture/s10.png)

### Step 11 : Access the Website
1. Copy the Public IP Address.

![IP](picture/s16.png)

2. Once the web server is restarted successfully, open any web browser and paste your **EC2 instance’s public IP address** in the address bar: 

![IP](picture/s13.png)

## Summary
In this project, we deployed a static food website on an AWS EC2 Ubuntu server using Apache2/Nginx. The process included downloading the website files, launching and connecting to the EC2 instance via SSH, installing a web server, transferring the files to /var/www/html/, restarting the service, and finally accessing the site through the public IP address in a browser.



