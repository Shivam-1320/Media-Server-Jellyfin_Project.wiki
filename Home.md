# Jellyfin Media Server Setup on AWS EC2 with Nginx Reverse Proxy & SSL

**1. Project Overview**

## ##  ##  Objective: Set up a secure, globally accessible Jellyfin media streaming server.
## ## ##   Components Used:
***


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
