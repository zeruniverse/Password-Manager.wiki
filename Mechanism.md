**This page introduces encryption mechanism.**    
  
<img width="1098" alt="mechanism" src="https://cloud.githubusercontent.com/assets/4648756/13795540/b0dfde78-eabe-11e5-8407-e5904dad59d2.png">   
##Key Generation    
+ Password_0 = REDUCED_INFO(Login Password)
+ Secret_key_0 = PBKDF2(Password_0, Iteration: 500)
+ Password_1 = Login Password + Secret_key_0
+ Login Signature = PBKDF2(Secret_key_0, Iteration: 500)
+ Confusion_Key = PBKDF2(SHA512(Password_1), Iteration: 500)  
  
REDUCED_INFO is a function to drop `one character information` but meanwhile gives different outputs for similar input string.
    
##Password From User Screen to Server  
1. User input account and corresponding password into web browser.
2. POST SHA512(`Login Signature` + time stamp sent from server) to server as authentication.
3. Web browser calculate the mapping alphabet which is related to SHA512(account) and `Confusion_Key`.
4. Using the mapping alphabet to map the raw password into a confusion password. Same characters might map to different characters. This prevents the attacker to get the pattern of your password. Mapping is based on `Password_1`
5. Using AES256 to encrypt confusion mapped password, as well as account and using `Secret_Key_0` as secret key.
6. POST AES256 encrypted account and password to server.
7. Server encrypt AES256 encrypted password again (S_password) and save encrypted account and S_password into database.  
    
##Password from Server to User Screen
1. POST SHA512(`Login Signature` + time stamp sent from server) to server as authentication.
2. Web browser calculate the mapping alphabet which is related to SHA512(account) and `Confusion_Key`.  
3. Server retrieve data from database, send back all encrypted strings. The password field will be decrypted from S_password to AES encrypted password by server before sent to client.   
4. Using AES256 to decrypt confusion mapped password, as well as account and using `Secret_Key_0` as secret key.   
5. Using the mapping alphabet to map the confusion password into raw password, based on `Password_1`.   
  
##Files  
From v9.09, Password Manager supports small binary file storage along with an account. This feature is enabled by default but users might turn it off in `funciton/config.php` by setting `$FILE_ENABLED = False`. This feature is useful when you want to store a ssh key, a certificate or some small images. However, it should not be used as another dropbox. In current design, file is base64 encoded and stored in database after encryption. If file becomes too large, the performance of the system will be undermined. Thus, we recommend you to keep files stored per entry within 500KiB. Since file part is much larger compared to text part, different design is adopted for files.   
+ File name is encrypted with `Secret_key_0` as passphrase by AES256.  
+ A random key is generated and encrypted with `Confusion_Key`, `Secret_key_0`, `File_Name` by the algorithm similar to passwords encryption. This random key is permanently associated with this file.      
+ Data is first encoded with base64 and then encrypted with the random key.  
+ Encrypted file name, key and data will be uploaded to server.  
+ Therefore, Data decryption is only related to the random key. If the user changes something, we only need to re-encrypt the random key associated with the data instead of the data itself.  
  
##PIN Authentication
1. User input `PIN`
2. Web browser generates a random `salt` of length 100 and put it in localstorage
3. web browser send SHA512(`PIN`+`salt`) as `pin_sig` to server
4. server receives `pin_sig` and generates an random `server_key` with length 29, send `server_key` to web browser
5. web browser encrypt `Secret_key_0` and `Confusion_Key` with (`PIN`+`server_key`) and store them in localstorage. `server_key` won't be stored in browser
6. When login, after inputing `PIN`, web browser send SHA512(`PIN`+`salt`) to server
7. Server receives `pin_sig`, if it's correct, send back `server_key`, otherwise, increase the `error_try` by 1
8. if `error_try` > 3, server delete this PIN record, the user needs to input username/password.
9. After receiving `server_key`, web browser is able to decrypt `Secret_key_0` and `Confusion_Key`
10. By using PBKDF2 with 500 iterations, web browser gets `login_sig` and it uses `username` in cookie and this `login_sig` to login.
11. If attacker gets access to your web browser, he needs `server_key` to decrypt `Secret_key_0` and `Confusion_Key`. Though `PIN` is much easier to enumerate, he only has 4 chances to guess. Or `server_key` will be permanantly deleted.
12. If attacker gets access to server, since he doesn't have encrypted `Secret_key_0` and `Confusion_Key`, he has nothing to decrypt.   
  
##Safety
+ If the hacker doesn't have the access to your web browser, he can only get SHA512(Login Signature + stamp sent from server) in the net. Assume he can extract Login Signature from the above information (which is already super difficult).
+ In chrome, it cost 2s to generate Login Signature from password_0. So it's hard to enumerate password_0
+ If the hacker gets Password_0, he still needs password_1 to map the pseudo password to the real password. But he can get your account name at this time. (Password_1 contains more information than password_0 thus whatever extra information the attacker inputs, the passwords on screen will look like true passwords. It's hard to verify whether the Password_1 is correct.)
+ If the hacker gets Password_0 and knows one of your real password. Since the mapping ALPHABET is different account by account (it's related to account name), he can't get the mapping for other accounts. The Password_1 will be hashed with PBKDF2, iteration 500 before mapping. If he decides to enumerate Password_1, every try costs 2s in Chrome.
+ If the hacker gets access to your login password, or web browser.....SO ONLY OPEN PASSWORD MANAGER IN TRUSTED DEVICES AND USE STRONG LOGIN PASSWORD!  

##Other
+ Kick out client after sometime of no action (done by JavaScript)  
+ Kick out client after sometime of no interaction with server (done by server)  
+ Block account and IP address for certain time after too many error attempts