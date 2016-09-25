Hackademic RTB1
===================

Today, September 2016, I will be hacking into Hackademic: RBT1, aurhored by mr.pr0n. The VM can be found here https://www.vulnhub.com/entry/hackademic-rtb1,17/. This is the first realistic hackademic challenge (root this box) by mr. p0rn

##### Objectives
Root the directory and find the **key.txt** file. 

##### Vulnerabilities Content
- Password in Plain Text
- Privilege Escalation
- Reused Credentials
- SQL Injection
- Unrestricted Upload of File with Dangerous Type

With that said.... let get started!

### Reconnaissance

First thing to do identify the target IP address. I typically use *arp-scan*. But you could also use *netdiscover*.

> ~# arp-scan - l
hackademic	VMware, Inc.

Now we find what ports are open using *nmap* on hackademic

> PORT   STATE  SERVICE VERSION
22/tcp closed ssh
**80/tcp open   http    Apache httpd 2.2.15 ((Fedora))**
| http-methods: 
|   Supported Methods: GET HEAD POST OPTIONS TRACE
|_  Potentially risky methods: TRACE
|_http-server-header: Apache/2.2.15 (Fedora)
|_http-title: Hackademic.RTB1  

Looks like nmap identified 2 ports: 
- 22/tcp ssh (which is closed)
- 80/tcp http (which is open!)

Since port 80 is open, we will open the web browser and see if we find anything interesting. At the same time we will perform several enumeration techniquest to get more aquanted with *hackademic*. 

-----

### Enumeration

Since there is a web port open, there are two tools that i like to used to scan the target web server. First we use *nikto* which scans the web server for know vulnerabilities.

> nikto -h hackademic
+ Server: nginx
+ /forums//admin/config.php: PHP Config file may contain database IDs and passwords.
+ /forums//adm/config.php: PHP Config file may contain database IDs and passwords.
+ /forums//administrator/config.php: PHP Config file may contain database IDs and passwords.
+ OSVDB-2411: /hola/admin/cms/htmltags.php?datei=./sec/data.php: hola-cms-1.2.9-10 may reveal the administrator ID and password.
+/phpMyAdmin/db_details_importdocsql.php?submit_show=true&do=import&docpath=../: phpMyAdmin allows directory listings remotely.

Nikto provide us a wealth full ofl various vulerabilities including that we can access a php config file which contains database IDs and passwords.

Secondly we use *dirb* that is a web content scanner. We use this tool to look for existing (or hidden) web objects. Essentially, this works by launching a dictionary based attack against a web server and analyzing the response. 
> dirb http://hackademic
---- Scanning URL: http://hackademic/ ----
+ http://hackademic/cgi-bin/ (CODE:403|SIZE:288)                             
+ http://hackademic/index.html (CODE:200|SIZE:1475)                          
+ http://hackademic/phpmyadmin (CODE:403|SIZE:290)                           
+ http://hackademic/phpMyAdmin (CODE:403|SIZE:290)     

phpmyadmin is most note worthy. But during the web recon and view-source: of hackademic, we can see that the page is referencing: http://hackademic/Hackademic_RTB1/

so I dirb to find additional directories

> dirb http://hackademic/Hackademic_RTB1/
> ---- Scanning URL: http://hackademic/Hackademic_RTB1/ ----
+ http://hackademic/Hackademic_RTB1/index.php (CODE:500|SIZE:1881)           
==> DIRECTORY: http://hackademic/Hackademic_RTB1/wp-admin/                   
==> DIRECTORY: http://hackademic/Hackademic_RTB1/wp-content/                 
==> DIRECTORY: http://hackademic/Hackademic_RTB1/wp-images/                  
==> DIRECTORY: http://hackademic/Hackademic_RTB1/wp-includes/                
+ http://hackademicHackademic_RTB1/xmlrpc.php (CODE:200|SIZE:42)   

Reconing on these we see the different directories. We also find a username that posted a comment: **NickJames**. Additionally in the url it is pointing to /Hackademic_RTB1/?p=9. if we change 9 to 8 we can find the hosting information: 

 **Starburst Theme** designed by Claire
powered by **WordPress 1.5.1.1** | valid XHTML and CSS 

at /Hackademic_RTB1/wp-login.php i used the username **nickjames** and the error prompt provided assurance that the user name was contained within the database and while I only hand an *incorrect password*. One options could be to bruteforce the password.. but that take a lot of resources. Perhaps WordPress 1.5.1.1 has a vulernability we could exploit. 

-----
#### WordPress 

Now that we know we are working with **WordPRess 1.5.1.1, we take a look at exploit db to see if we can utilize known vulnerabilities. 

##### Background
**WordPress** is a PHP and MySQL based content management publishing system. Due to a lack of input validation, WordPress is vulnerable to SQL injection and XSS attacks. 

##### Impact
An attacker could use the SQL injection vulnerabilities to gain information from the database. Furthermore the cross-site scripting (XSS) issues give an attacker the ability to inject and execute malicious script code or to steal cookie-based authentication credentials, potentially compromising the victim's browser. [^wordpressedit]

#### Attempt #1
Tried: https://www.exploit-db.com/exploits/1033/
SQL Injection Exploit for WordPress <= 1.5.1.1
This exploit shows the username of the administrator of the blog and his password crypted in MD5, you must only choose the correct version of the target. Usage:

> perl ./1033 [full_target_path] [target_version: 1 OR 2]

> ~# perl ./1033 http://hackademic/Hackademic_RTB1/wp-login.php/ 1

but was unable to retrieve username or password for admin

> [+] Connected to: http://192.168.1.14/Hackademic_RTB1/wp-login.php/
[-] Unable to retrieve username
[-] Unable to retrieve hash of password

#### Attempt #2
WordPress 1.5.1.1 <= 2.2.2 - Multiple Vulnerabilities

> ~# wget https://www.exploit-db.com/download/4397

>~# ruby ./4397 -t http://192.168.1.14/Hackademic_RTB1/wp-login.php -v "1.5.1.1"
> Pwnpress: Wordpress exploitation toolkit 0.2pub
> 'High quality antiblog guerrilla tools for the masses.'
> (c) 2006, 2007 Lance M. Havok <lmh [at] info-pull.com>
> Finished. Dumping results, if any.

no luck

#### Attempt #3
WordPress <= 1.5.1.1 sql injection "add new admin" exploit
> ~# perl ./1059 -h http://192.168.1.14/Hackademic_RTB1/wp-login.php
> [x] STEP 1 - TRY GET ADMIN INFO
> ERROR : Forum not vulnerable or bad prefix.r

no luck


-----
### References 
[10] Wordpress: Multiple vulnerabilities — GLSA 200506-04 (https://security.gentoo.org/glsa/200506-04)
 [^wordpressedit]: [wordpressedit](https://security.gentoo.org/glsa/200506-04) 

