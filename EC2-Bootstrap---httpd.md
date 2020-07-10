#!/bin/bash
sudo su
yum update -y
yum install -y httpd
echo '<h1>Hello Odel</h1>' > /var/www/html/index.html
systemctl start httpd
systemctl enable httpd
