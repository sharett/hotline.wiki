(Step 1.a.i) Do I need to enter a passphrase when establishing an RSA key?  Or do I leave it empty?  I have a mac; I am generating an RSA key through the terminal.

(Step 1.b.ii) When creating my droplet, do I need to choose a datacenter region different from the default?  My default is London 1.  

(Step 1.b.ii) Also, what is LEMP on 16.04, and how is it different from LAMP on 16.04?

MADE IT THROUGH STEP 1!

(Step 2.b.iv) Is the command "# su - <username>", with a space between the dash and the username?  Or is the command "# su -<username>" with no space there?  And what exactly is the confirmation supposed to look like after I've switched users?  My screen reads:  "To run a command as administrator (user "root"), use "sudo <command>" See "man sudo_root" for details."

(Step 2.b.viii) When I copy my public key, do I include the "ssh-rsa" at the beginning?  Do I include the "[username]@[Computer].local" part at the end?  When I refer back to step 1.a.ii.2.a, it says that my public key should start with "ssh-rsa".  So I assume that's going to be included.  But, also, step 1.a.ii.2.a says that my public key will end with "== rsa-key-[date]".  Mine doesn't.  The text file doesn't include this text.  Instead, it ends with "[username]@[Computer].local".

(Steps 2.b.xi.3 & 2.b.xi.4) I don't see these additional steps in the mac instructions.  

(Step 2.d.5) What should I see when I enter the command "# sudo ufw status"?  I see a lot more information than is presented in the mac instructions.  More specifically, the mac instructions say I should see something like this:
> Status: active  

> To                         Action      From  

> OpenSSH                    ALLOW       Anywhere  

> OpenSSH (v6)               ALLOW       Anywhere (v6)  

But I see this:

> WARN: / is group writable!  

> Status: active  

> To                         Action      From  

> 22                         LIMIT       Anywhere  
               
> 443                        ALLOW       Anywhere  
                  
> 80                         ALLOW       Anywhere   
                 
> OpenSSH                    ALLOW       Anywhere   
                 
> 22 (v6)                    LIMIT       Anywhere (v6)  
             
> 443 (v6)                   ALLOW       Anywhere (v6)  
             
> 80 (v6)                    ALLOW       Anywhere (v6)  
             
> OpenSSH (v6)               ALLOW       Anywhere (v6)  
 
(Step 2.e.vi) I am using a mac.  Is FileZilla a PuTTY thing?  I'm not sure how to follow the instructions regarding how to view the directory tree of my server.

(Step 2.e.viii) There are multiple "server_name" entries in the file.  So I'm not sure how to proceed.  There is the "server_name" entry under server { ... }.  Then there is one that's commented out under "# another virtual host using mix of IP-, name-, and port-based configuration server{ [...] }".  Then there's one that's commented out under # HTTPS server.  Since I'm setting up https, do I need to uncomment the last of these?



  