# LAMP Stack Deployment on AWS EC2

##  Project Overview
This project demonstrates the deployment and configuration of a LAMP (Linux, Apache, MariaDB, PHP) stack on an AWS EC2 instance. It showcases hands-on experience in cloud infrastructure setup, web server configuration, and database management.

##  What I Did
- Launched and configured an AWS EC2 instance (Amazon Linux)
- Installed and configured Apache (httpd) web server
- Installed PHP and verified setup using phpinfo()
- Installed and secured MariaDB using mysql_secure_installation
- Deployed phpMyAdmin for database administration
- Configured file permissions and web root directory (/var/www/html)
- Tested application accessibility via public IP

## Access
http://ec2-100-53-60-216.compute-1.amazonaws.com/phpmyadmin/index.php?route=/

## Technologies Used
- AWS EC2
- Apache (httpd)
- PHP
- MariaDB
- phpMyAdmin
- Linux (Amazon Linux)

##  Challenges Faced
- Case sensitivity issue in URL paths (phpMyAdmin vs phpmyadmin)
- File and directory permission errors<img width="762" height="345" alt="Screenshot 2026-04-05 230040" src="https://github.com/user-attachments/assets/f17907bf-f0bf-47b2-80bb-4d3192fc5128" />
<img width="1332" height="692" alt="Screenshot 2026-04-05 225846" src="https://github.com/user-attachments/assets/5d02ac33-1a0d-406b-a07a-0b5771ae589e" />

- Apache service configuration and restart issues
- Initial phpMyAdmin access troubleshooting

##  Key Learnings
- How to deploy and configure a LAMP stack in a cloud environment
- Linux file system structure and permissions
- Basic database security practices
- Troubleshooting real-world server issues

