# Installation on Ubuntu 16.04

These installation instructions were tested on Oracle VM VirtualBox and Ubuntu Desktop 16.04 iso.

Firstly ensure all your packages are up to date.

    sudo apt-get -y upgrade

Once the upgrade has completed the quickest setup is by running the supplied bash script.
Alternatively, you can manually execute the commands in the script

    cd ~
    sudo wget https://raw.githubusercontent.com/teepeeoz/verifyviasms/master/docs/ubuntu_install.sh
    sudo chmod +x ./ubuntu_install.sh

Execute the bash script 

    sudo ./ubuntu_install.sh

Check that it works

    http://<name or ip>/

If the PHP installation is good then you should get a message that there are setup errors

# Setting the environment

There are alternative methods for setting Environment values that are required.  One of these methods is to use the Apache2 site configuration which described below.

   sudo nano /etc/apache2/sites-available/000-default.conf

Inside the virtual host configuration add

    SetEnv TWILIO_SID yourSID
    SetEnv TWILIO_TOKEN yourToken
    SetEnv TWILIO_NUMBER yourNumber

**Note**: The values above are not enclosed in quotes

Save the changes to "000-default.conf"

## Optional Setting

Set the passphrase used on screen to provide a level of control to limit the use of the capability if it is exposed to the Internet or even inside large internal networks

    sudo nano /var/www/html/settings.php

Choose a passphrase and find the sha256 hash of that passphrase. Use an online function to generate the hash such as [http://www.xorbin.com/tools/sha256-hash-calculator](http://www.xorbin.com/tools/sha256-hash-calculator).  Enter the sha256 for the passphrase hash: 

    $PASSPHRASE_HASH = "xxxxx";

Save the changes to "settings.php"

Restart Apache2

    sudo /etc/init.d/apache2 restart

Check that it works

    http://<name or ip>/

# Finally

Once you ave completed testing, change $COUNTER_MAX to set the maximum number of requests per day

    sudo nano /var/www/html/settings.php
    $COUNTER_MAX = 12345;

Save the settings and restart Apache2

    sudo /etc/init.d/apache2 restart

# Debug

If the Web page fails to execute or there are errors then check the log

    sudo tail -n 10 /var/log/apache2/error_log

Alternatively add display errors to the "index.php" file at the beginning

    ini_set('display_errors', 1);
    ini_set('display_startup_errors', 1);
    error_reporting(E_ALL);
