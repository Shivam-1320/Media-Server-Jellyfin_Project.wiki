# Jellyfin Media Server Setup on AWS EC2 with Nginx Reverse Proxy & SSL

**1. Project Overview**
     
Objective: Set up a secure, globally accessible Jellyfin media streaming server.
Components Used :

  1. *   Cloud: AWS EC2 (Ubuntu/Linux instance) 
  1. *   Media Server: Jellyfin  
  1. *   Reverse Proxy: Nginx
  1. *   Domain: Hostinger
  1. *   SSL: Certbot (Let’s Encrypt)  

**2. AWS EC2 Instance Setup**
     Objective: Set up a secure, globally accessible Jellyfin media streaming server.

 Step 1: Create an EC2 Instance
 Log in to AWS Console → EC2 → Launch Instance.
 Choose Ubuntu 22.04 LTS (or your preferred OS).
 Select an instance type (t2.medium for better performance).

 Configure security group:
 **Allow:**

*  TCP 22 (SSH)
*  TCP 80 (HTTP)
*  TCP 443 (HTTPS)
*  TCP 8096 (Jellyfin default port)

 
** Launch and connect via SSH:
    `ssh -i your-key.pem ubuntu@your-ec2-public-ip`

**3. Install Jellyfin**

`sudo apt update && sudo apt upgrade -y`

`curl -s https://repo.jellyfin.org/install-debuntu.sh | sudo bash`

`sudo apt update`
`sudo apt install -y jellyfin`
`sudo systemctl enable --now jellyfin`






![image](https://github.com/user-attachments/assets/6b32edf8-0250-4f31-8c9d-e9a171c33b9c)


 >  If you are using another os this is the official website with instructions for download jellyfin > [Download JellyFin](https://jellyfin.org/downloads/linux)




`sudo systemctl status jellyfin`

> **Allow Firewall (if enabled)**  ` sudo ufw allow 8096/tcp`




After complete installation and run service successfully you can > Open Jellyfin at:   http://your-ec2-public-ip:8096


![image](https://github.com/user-attachments/assets/ea48632f-262d-4d3b-86ef-85e7593e710c)

Complete the initial setup (create an admin user, add media libraries).
***





**4. Install & Configure Nginx as a Reverse Proxy**

   1: Install Nginx

  `sudo apt update`

  `sudo apt install nginx -y`

2:  **Configure Nginx as a Reverse Proxy**


   > Create a new Nginx config at `sudo vim /etc/nginx/sites-available/jellyfin`


***

 
  server { 
  
     listen 80;
     server_name yourdomain.com;
     location / {
        proxy_pass http://localhost:8096;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}


***
![image](https://github.com/user-attachments/assets/fb56df85-86b1-413c-a23f-3a181a2ebd0e)


**Chnage the domain with your own domain name**


***



** Enable the Config & Restart Nginx**

`sudo ln -s /etc/nginx/sites-available/jellyfin /etc/nginx/sites-enabled/`

 > Syntax check your configuration `sudo nginx -t`

`sudo systemctl restart nginx`










