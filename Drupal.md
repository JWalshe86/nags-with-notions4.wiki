## Drupal Framework 

Drupal works for free on cpanel!
![image](https://github.com/user-attachments/assets/95c8e1e2-05c9-4b34-8822-03d497fb5f14)

[create-landing-page](https://evolvingweb.com/blog/creating-landing-pages-drupal-8-and-paragraphs)
### Nav Bar Edit

Added layout builder module
Added entity_reference_revisions & paragraphs modules

Created Fields
![image](https://github.com/user-attachments/assets/92cc87f3-454b-4218-bf83-70dc802169e3)

Needed to use this [to enable & use paragraph](https://it.umn.edu/services-technologies/how-tos/drupal-enable-use-paragraphs)

Installed bootstrap 5 theme Bootstrap5 3.0.13

![image](https://github.com/user-attachments/assets/114ba162-3d52-43b4-8e8d-f8dcf840c408)

Need to remove these:
![image](https://github.com/user-attachments/assets/3a08d912-e448-428a-9117-45a3a1fa7720)

The below worked
[how to remove the label from over image](https://www.inmotionhosting.com/support/edu/drupal/remove-label-field/#:~:text=After%20locating%20your%20desired%20content,Save%20button%20at%20the%20bottom.)

### Connecting drupal local to cpanel

[How to install composer](https://shaonmajumder.medium.com/how-to-install-composer-on-ubuntu-22-04-a12b07fddecd)

```
sudo apt install php-cli unzip
```
![image](https://github.com/user-attachments/assets/4abd7577-0e09-4075-a8cb-46d22a2ff37b)

![image](https://github.com/user-attachments/assets/bfd5eca3-3f2e-4ed5-8b1d-43a6ab92b901)

```
composer create-project drupal/recommended-project nags-with-notions4
```
![image](https://github.com/user-attachments/assets/8c2839dc-45bc-405a-9e18-bf3173558ee7)

Put this config settings.php found in web/sites/default
```
  $databases['default']['default'] = [
    'database' => 'ol5wws00_crudsystem2',
    'username' => 'root',
    'password' => 'Sunshine7!',
    'host' => '127.0.0.1',
    'port' => '3306',
    'driver' => 'mysql',
    'prefix' => '',
    'collation' => 'utf8mb4_general_ci',
  ];

```

Used 
```
sudo apt install php
```
Installing drush
```
composer require drush/drush
```

🐛 
![image](https://github.com/user-attachments/assets/db48412f-8028-4e4b-b77b-f81d1c1d642f)

I've gone to php.ini in both teh phpdbg dir & cli dir
I've then uncommented the extensions 

![image](https://github.com/user-attachments/assets/7c412ba8-f91b-4b0f-81f9-fa42fbf70b10)

Installing Lando

```
/bin/bash -c "$(curl -fsSL https://get.lando.dev/setup-lando.sh)"
```
Drush installed using lando
![image](https://github.com/user-attachments/assets/301cc1d4-cc6b-4972-8dd0-cf568bfc006f)

****Uninstall all these & will try docker route

🎉 Moved drupal created site to htdocs & setup rendered
![image](https://github.com/user-attachments/assets/b3530c5b-5cdb-44ab-b2fa-8a65594c8c8b)

![image](https://github.com/user-attachments/assets/fa905369-b456-4d74-a720-e72f964f4a9d)

![image](https://github.com/user-attachments/assets/5a3bf9df-f451-486b-983e-852a2abc8b0f)

Drupal tables added to phpmyadmin
![image](https://github.com/user-attachments/assets/edac859b-4dca-432d-b12e-bdc10371613c)

## Transfer sql db from cpanel site

Exported the cpanel related db
![image](https://github.com/user-attachments/assets/793e2adc-1696-4a51-8a5f-776cb77f2a89)

🐛 drush cr fails 
```
No such file or directory [Tip: Drupal was attempting to connect to the database server via a socket, but the socket file could not be found. A Unix socket file is used if you do not specify a host name or if you specify the spe
  cial host name localhost. To connect via TPC/IP use an IP address (127.0.0.1 for IPv4) instead of "localhost". This message normally means that there is no MySQL server running on the system or that you are using an incorrect Unix socket file name whe
  n trying to connect to the server.]
```

🐛 Locked out of phpmyadmin

![image](https://github.com/user-attachments/assets/0bf50407-d866-4782-94ed-54397a955400)

Went to opt/lammp bin & now back in as root user to lampp mysql 
password `Sunshine7!`
![image](https://github.com/user-attachments/assets/a5006159-3f3a-4e39-a352-8c21b35c013a)
Databases are different to phpmyadmin
![image](https://github.com/user-attachments/assets/0d27a4a0-f868-48ca-ab65-3ee73d96cd6f)
Entered the lando docker mysql container. 
Used 
```
mysql -u root
```
DB's in here not same as phpmyadmin either. Drupal 10 is here though.
![image](https://github.com/user-attachments/assets/beb95309-d0dd-4479-9646-397e70ac0589)

** So I've 3 mysql setups. The one for nwn4 local has locked out after importing a db from the cpanel mysql db **

The dbname doesn't match drupal v drupal10
```
lando drush status
```
![image](https://github.com/user-attachments/assets/c5c5725e-0991-4b4e-a6bb-51dcadf92c2b)

Created drupal db
```
CREATE USER 'drupal'@'127.0.0.1' IDENTIFIED BY 'drupal'; 
```

Going to purge xampp & not use root as user for dbs going forward. 

Actually got back in by changing the opt/lampp/phpmyadmin/config.inc.php
![image](https://github.com/user-attachments/assets/6c96ea17-0fd6-4795-8841-fa1685321026)


![image](https://github.com/user-attachments/assets/048c768e-a8f7-4df1-a0d2-c87fbff07841)

🐛 
```
The phpMyAdmin configuration storage is not completely configured, some extended features have been deactivated. [Find out why](http://localhost/phpmyadmin/index.php?route=/check-relations).
Or alternatively go to 'Operations' tab of any database to set it up there.
```
I had uncommented server extension options in config.inc.php yesterday. I didn't comment them back. Commenting them back removed the errors.

Found the PID for what's running on port 3306 using
```
sudo netstat -tulpn 
```
Then found where it's running from using
```
sudo ls -l /proc/<pid>/exe
```
It's usr/sbin/mysqld

Used 
```
sudo kill -9 <pid>
```
Nothing running on port 3306 now

Uninstall xampp & will go again tomorrow

[Re-installed xampp & found reason why it may get blocked](https://github.com/JWalshe86/dotfiles_github/wiki/Xampp#install-xampp)

![image](https://github.com/user-attachments/assets/e83e3925-e35b-4c5c-8af4-a9c7b9b57215)

## Retry connect to drupal using xampp

Used 
```
lando composer create-project drupal/recommended-project nags-with-notions4
```
![image](https://github.com/user-attachments/assets/6e00ca1c-72d5-4a00-8b17-39b3c04c47eb)

Used 
```
lando init
```
![image](https://github.com/user-attachments/assets/0c65b342-4012-4ba3-ba84-d3070f26e6f9)

lando installs composer to local/bin/composer

installing drush with
```
lando composer require drush/drush
```
🐛 
![image](https://github.com/user-attachments/assets/a350afb7-b989-4c30-abb4-a727788d62c2)

went to sites/default/settings.php
BEFORE
![image](https://github.com/user-attachments/assets/d4a19a3e-5b9f-4cad-af37-035b46291526)
After
![image](https://github.com/user-attachments/assets/924a6da3-1a52-4ab1-a6ea-504977c8acc0)

Created drupal db & password is drupal
![image](https://github.com/user-attachments/assets/e72f6dd7-af78-4136-8ead-e2036357df2c)

![image](https://github.com/user-attachments/assets/3feb8647-869c-4ae6-a666-69a9496a833a)

drupal site renders with localhost/nags-with-notions4.0/web
![image](https://github.com/user-attachments/assets/e7da21d9-174a-4412-935a-9d279c807906)

php settings in config.inc.php that much match settings in phpmyadmin for me not to get locked out
![image](https://github.com/user-attachments/assets/e2337e36-73be-47a7-92dc-c33595fdf48c)

set this in default.settings.php
![image](https://github.com/user-attachments/assets/e6cab6d1-f6fc-4acc-b79f-f401755f9a32)

in etc/my.cnf the socket is 
![image](https://github.com/user-attachments/assets/122d3b14-2945-4078-9d44-0bdaa970365b)

which seems correct.

went to xampp phpmyadmin
Set up a new db 'mysite'
Then in the drupal ui db set up. I entered mysite, user root & the default root password `Sunshine7!` and it worked!

This was automatically created in settings.php
![image](https://github.com/user-attachments/assets/8322be2c-fe7e-424d-897c-fcc8b204dfdd)

changed 'localhost' to '127.0.0.1' in Connection.php

uncommented this in settings.php
![image](https://github.com/user-attachments/assets/63fc0472-1128-4cc0-a889-593a4090cb65)

The ::: may be an issue
![image](https://github.com/user-attachments/assets/1cbdd7d5-1696-462b-b7fc-f878d2898314)

Used
```
lando mysql

```
got the following
![image](https://github.com/user-attachments/assets/f2b4990c-8249-47ba-9200-fbff78d863f2)

This is a db in a docker container & may explain why it's not linking to mysql at localhost/127.0.0.1



🎉 🎉 🎉 Finally - i was using mysql settings for the xampp mysql but lando uses one in a container. Changing the host to 'database' was the 
biggest difference. 
THis came from the [lando docs](https://docs.lando.dev/plugins/drupal/config.html)
![image](https://github.com/user-attachments/assets/9c30869b-d101-4167-8004-27dadfd5fb3f)

I wasn't doing this:
![image](https://github.com/user-attachments/assets/0726acad-2e2c-4f69-8266-6d7243713f61)


![image](https://github.com/user-attachments/assets/69ae6f41-43d7-4aa7-897a-515a84e087e0)

[lando & phpmyadmin](https://blog.42mate.com/using-phpmyadmin-on-lando/)

## Lando

```
lando ssh -s appserver -c env | grep LANDO_
```
Gave me all the lando env info
![image](https://github.com/user-attachments/assets/fde71135-c2da-40cd-82e6-2fb5d5040d1c)

used 
```
lando drush si
```
![image](https://github.com/user-attachments/assets/bf39b5a8-b4cb-4164-8d74-7a883b3e5c20)


Added this to settings.php
![image](https://github.com/user-attachments/assets/b8239320-d12b-4eaa-8d62-1113907b70f3)
and site shows locally!

![image](https://github.com/user-attachments/assets/1a67bf96-4819-46eb-baba-188c4055e6e9)

Used this
```
![image](https://github.com/user-attachments/assets/eca55bd3-dd37-4a64-9a26-1928b45e6c32)
```
Now in as admin
![image](https://github.com/user-attachments/assets/42701923-3ff9-4a47-9486-7b2b1ef23d0b)

Local to terminal working
![image](https://github.com/user-attachments/assets/efc08d6f-a33b-453a-832a-a375c5e0e72d)

## [Upload local drupal site to Cpanel](https://youtu.be/QbLIDireUSg?si=hRPiLPn3B_cC1ZFP)

## PHPMYADMIN & LANDO

The following code in .lando.yml allowed phpmyadmin to render & it has the drupal10 db
🎉 
![image](https://github.com/user-attachments/assets/23ddd653-c64f-47b9-bf85-8f3ffc68e213)

* Export localhost drupal10 db
![image](https://github.com/user-attachments/assets/3f00fdd4-0eec-40d1-bb77-861f68717baf)

Imported drupal 10 db to cpanel on newly created drupal10 db for cpanel
![image](https://github.com/user-attachments/assets/32ac75a0-8526-40fa-b6a4-17abe3561aec)

this video showed [how to edit settings.php in cpanel](https://youtu.be/tSKdOkEFvzY?si=uBCk9L2X9hrMXgTY)

looks like uploaded drupal site working
![image](https://github.com/user-attachments/assets/3321a3cd-ef22-40f8-949e-1a80aa2d7a31)

Drupal already installed
![image](https://github.com/user-attachments/assets/3dc8ff45-732e-47b7-9e2a-22691fe095f2)

Looks like I can [clone using Softaculous](https://www.softaculous.com/docs/enduser/clone/)

Doesn't work
I can download the dir for the drupal site from cpanel & use it locally


[how to manually clone a site using cpanel](https://cpanel.net/blog/tips-and-tricks/how-to-clone-a-website-in-cpanel/)
 * copied all files into new dir in cpanels file manager
 * compressed the new dir
 *  downloaded the compressed dir
 * extracted it to \\wsl.localhost\Ubuntu\opt\lampp\htdocs
Pretty high volume..
![image](https://github.com/user-attachments/assets/d5ac7699-a06d-475b-b49b-8b9b2208003e)

* Created new database in landos phpmyadmin `nags-with-notions4.0_copy`
* Exported db from cpanels phpmyadmin
* Imported cpanels sql into lando's phpmyadmin
![image](https://github.com/user-attachments/assets/778d5055-23d6-4391-ba83-7cc25d8e2e0b)
Put this code at base of settings.php in newly moved nwn4.0_copy
```
$databases['default']['default'] = array (
  'database' => 'nags-with-notions4.0_copy',
  'username' => 'root',
  'password' => 'Sunshine7!',
  'prefix' => '',
  'host' => 'database',
  'port' => '3306',
  'isolation_level' => '',
  'driver' => 'mysql',
  'namespace' => 'Drupal\\mysql\\Driver\\Database\\mysql',
  'autoload' => 'core/modules/mysql/src/Driver/Database/mysql/',
);
$settings['config_sync_directory'] = 'sites/default/files/';
```

Getting a 403 error when using the copied version of nwn

These settings allow me to enter the drupal site for nwn4.0
```
$databases['default']['default'] = array (
  'database' => 'drupal10',
  'username' => 'drupal10',
  'password' => 'drupal10',
  'prefix' => '',
  'host' => 'database',
  'port' => '3306',
  'isolation_level' => '',
  'driver' => 'mysql',
  'namespace' => 'Drupal\\mysql\\Driver\\Database\\mysql',
  'autoload' => 'core/modules/mysql/src/Driver/Database/mysql/',
);
$settings['config_sync_directory'] = 'sites/default/files/config_RE86HzW1_dldTl1lUF1w99J0867nLD7oIZy9ES9nCLkXUdKA7bjYqinp-iXFe20PmalLEthSvw/sync';
```

🎉 🎉 💯 Successfully cloned local drupal site to cpanel
![image](https://github.com/user-attachments/assets/73b815ec-7e68-4b8d-a568-d5cbc2343119)

cpanel settings.php
```
$databases['default']['default'] = array (
  'database' => 'ol5wws00_nags-with-notions4.0',
  'username' => 'ol5wws00_root',
  'password' => 'Sunshine7!!',
  'prefix' => '',
  'host' => 'localhost',
  'port' => '3306',
  'isolation_level' => '',
  'driver' => 'mysql',
  'namespace' => 'Drupal\\mysql\\Driver\\Database\\mysql',
  'autoload' => 'core/modules/mysql/src/Driver/Database/mysql/',
);
$settings['config_sync_directory'] = 'sites/default/files/config_RE86HzW1_dldTl1lUF1w99J0867nLD7oIZy9ES9nCLkXUdKA7bjYqinp-iXFe20PmalLEthSvw/sync';
```
Trusted host patterns:
```
$settings['trusted_host_patterns'] = [
    '^localhost$',
    '^nagswithnotions\.ie$',
    '^127\.0\.0\.1$',    
    '^lndo\.site$',
    '^.+\.lando\.site$',
    '^lando\.site$',
    '^nags-with-notions40\.lando\.site$',
];
```



-------------------------------------------------------------------------------------------------------------------------------------------------------

[edit site cloning](https://github.com/JWalshe86/nags-with-notions4/wiki/Drupal/_edit)
