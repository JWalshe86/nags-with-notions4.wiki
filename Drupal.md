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

Put this config into default.settings.php found in web/sites/default
```
  $databases['default']['default'] = [
    'database' => 'ol5wws00_crudsystem2',
    'username' => 'root',
    'password' => 'Sunshine7!',
    'host' => 'localhost',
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









