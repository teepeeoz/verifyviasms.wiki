## Welcome to the Verify via SMS wiki!

The wiki is your source of documentation on the project.

The content is being slowly constructed, so it is a little sparse at the moment.

There are instructions for:

* [Ubuntu install](https://github.com/teepeeoz/verifyviasms/wiki/Ubuntu-Install)
* [Amazon EC2 install](https://github.com/teepeeoz/verifyviasms/wiki/Amazon-EC2-Install)
* [Digital Ocean install](https://github.com/teepeeoz/verifyviasms/wiki/Digital-Ocean-Install)


### Security

The application has not been hardened nor undergone rigorous testing.

To limit the SMS send capability there is a passphrase that can be applied and the user will be required to enter this passphrase to send SMS.  There is a second level of restriction in that the number of message that can be sent in any one day is governed by a setting.

To set your own passphrase you need to generate a SHA-256 hash.  To do so, you can use an online tool like http://www.xorbin.com/tools/sha256-hash-calculator.  The has value is saved in the settings.php file.
