1. Install PHP (5.6+), MySQL (MariaDB) and WebServer(IIS, Apache or Nginx) in your server. Make sure PDO is supported
2. Create a database in your MySQL server for this password manager
3. Import ``initial.sql`` into that database
4. Download ``src`` folder in this repository **from [newest Release](https://github.com/zeruniverse/Password-Manager/releases/latest)**, and edit ``src/function/config.php`` with your configuration (database and etc., see comments in this file)  
   + Make sure you put $HOSTDOMAIN as https://example.com/ if your domain is example.com. Don't miss the last '/'. Otherwise, https://example.com.attacker.com/ can pass the check.
5. Upload files in ``src`` folder to your web server, along with your edited `src/function/config.php`
6. Though your login password won't be transmitted in the network, you still need to enable SSL to avoid MIMA. Malicious JavaScript stealing password might be injected into the page if HTTP is used. **For this reason, we only support HTTPS.**
7. If you enabled file feature, make the maximal allowed packet size larger in `my.cnf` and `php.ini`. Don't forget to restart `mysqld` after editing `my.cnf`
7. Open webpage in web browser
8. Click Signup to register an account. (If you don't want others to sign up, just delete `signup.php` and `reg.php` after you are done)
9. You are done!
10. Remember your password to login. No one can recover your data if you lose that!  
  
## Debug  
If Password Manager doesn't work properly after installation, try following:     
1. Goto [demo site 1](http://phppasswordmanager.sourceforge.net/) or [demo site 2](http://pas.jeffery.cc/), try if your bug can be reproduced there. If so, go to step 3.  
2. If your bug can't be reproduced in demo site, it's most likely you didn't install password manager correctly. Carefully check ``src/function/config.php`` to see if you make any mistake there and make sure you didn't edit other files in `src` folder. Then enable PHP debug in `php.ini` and check httpd error log.  
3. [submit an issue](https://github.com/zeruniverse/Password-Manager/issues/new) with steps to reproduce the bug. If your bug can be reproduced in demo site, you don't need to provide any other information. Otherwise, provide error log and PHP debug output.