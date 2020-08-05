**This guide is for new installation. If you want to upgrade from old versions, use [upgrade guide](https://github.com/zeruniverse/Password-Manager/wiki/Upgrade-Password-Manager)**

1. Install PHP (7.1+), MySQL (MariaDB) and WebServer(IIS, Apache or Nginx) in your server. Make sure PDO is supported
2. Create a database in your MySQL server for this password manager
3. Import ``initial.sql`` into that database
4. Download ``src`` folder in this repository **from [newest Release](https://github.com/zeruniverse/Password-Manager/releases/latest)**, and edit ``src/function/config.php`` with your configuration (database and etc., see comments in this file)  
   + Make sure you put $HOSTDOMAIN as https://example.com/ if your domain is example.com. Don't miss the last '/'. Otherwise, https://example.com.attacker.com/ can pass the check.
5. Upload files in ``src`` folder to your web server, along with your edited `src/function/config.php`
6. Set up HTTPS (required). Use [Let's encrypt](https://letsencrypt.org/) if you need a free certificate. Set header `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` on your server if you don't decide to use invalid certificate in the future (e.g. self-signed certificate). *If you decide to use invalid certificate, this password manager might work. But no support will be provided for using invalid certificate*. 
7. If you enabled file feature, make the maximal allowed POST packet size at least 15MB in `my.cnf` and `php.ini` (post_max_size) and `httpd.conf` (note, you might need to change SecRequestBodyNoFilesLimit in mod_security.conf). The files are posted as a string so changing max upload file size doesn't work. Don't forget to restart `mysqld` and `httpd`.
8. If you enabled email verification feature, make sure your configuration works by testing API using your configuration (https://sendgrid.com/docs/API_Reference/Web_API/mail.html). If you use invalid settings, your email will not be sent out and you will not be able to login.
7. Open webpage in web browser
8. Click Signup to register an account. (If you don't want others to sign up, just set `$ALLOW_SIGN_UP` to `false` in `config.php` after you are done. If you feel insecure, you can further delete `signup.php` and `reg.php` but it's not required)
9. You are done!
10. Remember your password to login. No one can recover your data if you lose that!  
  
## Debug  
If Password Manager doesn't work properly after installation, try following:     
1. Goto [demo site 1](http://phppasswordmanager.sourceforge.net/) try if your bug can be reproduced there. If so, go to step 3.  
2. If your bug can't be reproduced in demo site, it's most likely you didn't install password manager correctly. Carefully check ``src/function/config.php`` to see if you make any mistake there and make sure you didn't edit other files in `src` folder. Then enable PHP debug in `php.ini` and check httpd error log.  
3. [submit an issue](https://github.com/zeruniverse/Password-Manager/issues/new) with steps to reproduce the bug. If your bug can be reproduced in demo site, you don't need to provide any other information. Otherwise, provide error log and PHP debug output.