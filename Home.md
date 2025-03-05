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


> Allow firewall if enabled `sudo ufw allow 'Nginx Full'`


## Step 4: Set Up a Custom Domain

1 Go to your External DNS Provider (GoDaddy, Namecheap, etc.) IN my case **hostinger**.

  > Add an A Record for yourdomain.com pointing to your EC2 instance's public IP.


![image](https://github.com/user-attachments/assets/ba37d285-a2ac-4204-96ed-f4fd3fc48634)

Test the domain resolution:  `nslookup yourdomain.com`

> If it resolves to your EC2 IP, it's working.


![image](https://github.com/user-attachments/assets/bec6f912-cb26-4685-b36f-0b2b51e5f02e)



##  Step 5: Enable HTTPS with Let's Encrypt (Certbot)

   `sudo apt install -y certbot python3-certbot-nginx`

  ` sudo certbot --nginx -d yourdomain.com`   

   > Change with your original domain name

   Enter your email address which used for urgent renewal and security notices the ...Y Y Y 
***

**  Renew Certificates Automatically**

   ` sudo crontab -e`

  Add the following line  >  `0 0 * * * certbot renew --quiet`


   > This renews the certificate every day at midnight.

## Step 6: Test & Secure the Setup


 Restart Everything & Check Status

`sudo systemctl restart jellyfin nginx`
`sudo systemctl status jellyfin nginx`


##  7: Modify Nginx for HTTPS


  `sudo systemctl stop nginx `

 `sudo vim /etc/nginx/sites-available/jellyfin`


![image](https://github.com/user-attachments/assets/d3a82f67-b4d6-4215-9bca-57435430fb88)

  Download config > [Nginx HTTPS Config](https://github.com/Shivam-1320/Media-Server-Jellyfin_Project/blob/main/Jellyfin.config)

> Chnage your domain name insdie the config file


  ` sudo systemctl restart nginx`


##   8: Test and Access Jellyfin

    > Open your browser and visit:

    http://yourdomain.com   >>>  Should redirect to  >>>    https://yourdomain.com 

    Check HTTPS:

    Ensure the lock icon appears in the browser.
***


![image](https://github.com/user-attachments/assets/8ee02931-51df-475d-bf33-e86602e060a9)















