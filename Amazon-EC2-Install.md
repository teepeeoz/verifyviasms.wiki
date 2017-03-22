
_DRAFT NOTES_

# Installation on Amazon EC2 instance

You will need an Amazon account to perform this installation.

Sign in to AWS and Launch an EC2 instance

From the machines, choose the Amazon Linux AMI.  This should be the first option.

The size of the instance can be t2.micro, so it is eligible for the free tier.

Review the instance and Launch

By default the instance is only enabled for SSH traffic on port 22.  Modify the attached security group to the instance to allow port 80/443 traffic or assign an existing security group which allows ports 80/443

Get your PEM to enable SSH 

SSH to your new Amazon machine and login as ec2-user

Firstly ensure all your packages are up to date.

    sudo yum -y upgrade

Once the upgrade has completed the quickest setup is by running the supplied bash script.
Alternatively, you can manually execute the commands in the script with sudo as applicable

    cd ~
    sudo wget https://raw.githubusercontent.com/teepeeoz/verifyviasms/master/docs/amazon_ami_install.sh
    sudo chmod +x ./amazon_ami_install.sh

Execute the bash script 

    sudo ./amazon_ami_install.sh

Check that it works

    http://<name or ip>/

If the PHP installation is good then you should get a message that there are setup errors

# Setting the environment

There are alternative methods for setting Environment values that are required.  One of these methods is to use the Apache site configuration which described below.

   sudo nano /etc/httpd/conf/httpd.conf

Add to the end of the file

    SetEnv TWILIO_SID yourSID
    SetEnv TWILIO_TOKEN yourToken
    SetEnv TWILIO_NUMBER yourNumber

**Note**: The values above are not enclosed in quotes

Save the changes to "httpd.conf"

## Optional Setting

Set the passphrase used on screen to provide a level of control to limit the use of the capability if it is exposed to the Internet or even inside large internal networks

    sudo nano /var/www/html/settings.php

Choose a passphrase and find the sha256 hash of that passphrase. Use an online function to generate the hash such as [http://www.xorbin.com/tools/sha256-hash-calculator](http://www.xorbin.com/tools/sha256-hash-calculator).  Enter the sha256 for the passphrase hash: 

    $PASSPHRASE_HASH = "xxxxx";

Save the changes to "settings.php"

Restart Apache

    sudo service httpd restart

Check that it works

    http://<name or ip>/

# Finally

Once you ave completed testing, change $COUNTER_MAX to set the maximum number of requests per day

    sudo nano /var/www/html/settings.php
    $COUNTER_MAX = 12345;

Save the settings and restart Apache2

    sudo service httpd restart

# Debug

If the Web page fails to execute or there are errors then check the log

    sudo tail -n 10 /var/log/httpd/access_log

Alternatively add display errors to the "index.php" file at the beginning

    ini_set('display_errors', 1);
    ini_set('display_startup_errors', 1);
    error_reporting(E_ALL);







