# AWS EC2 Deployment Guide

## Overview
Deploy ASP.NET Core API to Ubuntu EC2 using Nginx and systemd.

---

## Steps

1. Publish project
   dotnet publish -c Release -o out

2. Upload to EC2
   scp -i key.pem out.zip ubuntu@<IP>:/home/ubuntu/

3. Extract
   unzip out.zip -d /home/ubuntu/ecommerce

4. Configure systemd
   sudo systemctl daemon-reload
   sudo systemctl enable ecommerceapi
   sudo systemctl start ecommerceapi

5. Configure Nginx
   sudo nginx -t
   sudo systemctl reload nginx

6. Test
   curl http://localhost/health
