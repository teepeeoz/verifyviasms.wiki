# Installation on Ubuntu 16.04


Firstly ensure all your packages are up to date.

    sudo apt-get -y upgrade

Once the upgrade has completed the quickest setup is by running the supplied bash script.
Alternatively, you can manually execute the commands in the script

    cd ~
    sudo wget https://raw.githubusercontent.com/teepeeoz/verifyviasms/master/docs/ubuntu_install.sh
    chmod +x ./ubuntu_install.sh

Execute the bash script 

    sudo ./ubuntu_install.sh

Check that it works

    http://<name or ip>/

If the PHP installation is good then you should get a message that there are setup errors

# Setting the environment

There are alternative methods for setting Environment values

   sudo nano /etc/apache2/sites-available/000-default.conf

# Inside the virtual host configuration add
    SetEnv TWILIO_SID <your SID>
    SetEnv TWILIO_TOKEN <your token>
    SetEnv TWILIO_NUMBER <your number>

Save the changes to "000-default.conf"

Set the passphrase - optional

    sudo nano /var/www/html/settings.php

Refer to settings text

    $PASSPHRASE_HASH = "xxxxx";

Save the changes to "settings.php"

Restart Apache2

    sudo /etc/init.d/apache2 restart

Check that it works

    http://<name or ip>/


# Finally

Once you ave completed testing, 

Change $COUNTER_MAX to set the maximum number of requests per day

    sudo nano /var/www/html/settings.php
    $COUNTER_MAX = 12345;
