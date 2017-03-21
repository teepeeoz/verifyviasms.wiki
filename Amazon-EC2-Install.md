
_DRAFT NOTES_

Sign in to AWS

Launch instance

Choose the Amazon Linux AMI

t2.micro

Review and Launch

Assign security group to allow ports 80/443

Get your PEM to enable SSH 

SSH to your new Amazon machine and login as ec2-user

Run the script (check on www group)


Nano for setenv is different
 sudo nano /etc/httpd/conf/httpd.conf

add to end



sudo service httpd restart


sudo tail -n 10 /var/log/httpd/access_log







