In order for the 'include html' to work I had to server the html using a server. I used [vim-live-server](https://github.com/wolandark/vim-live-server). 

Firstly I had to import live-server. I used npm as per [live-server](https://www.npmjs.com/package/live-server). 

```
npm install -g live-server
```
There was an [error](https://github.com/JWalshe86/dotfiles_github/wiki/permissions-%E2%80%90-global-npm-install) installing this but eventually got it installed.

Also installing browser-sync
```
npm install -g browser-sync
```

In order to run the live server I type

```

Running now
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/9232ca93-d4e2-4f90-8e6f-39eeb30a4e9f)

StartLiveServer

```

In the vim command line. It defaults to localhost:8080 but can be changed with e.g StartLiveServerOnPort 9000

StartLiveServer started working after the following command:
```
git clone https://github.com/wolandark/vim-live-server.git ~/.vim/pack/plugins/start/vim-live-server/
```
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/3d8ce419-5d34-42e2-a38d-e2535c5220dc)

🐛 Failed to open stream: Permission denied in include() (line 571 of /opt/lampp/htdocs/nags-with-notions4.0/vendor/composer/ClassLoader.php).

![image](https://github.com/user-attachments/assets/48f7bd78-c50a-4f28-9331-04e4bab1a5a3)

This error was because I needed to run the site on Lando & not xampp

##  Drupal SI page show #16

Fix drupal si page rendering instead of normal site upon running lando start 

I accidently deleted settings.php. This shows that I need to have this site on github.

Putting settings.php back & site now runs 
![image](https://github.com/user-attachments/assets/9b02f3c2-eb33-4f08-8efe-a5009b0bd294)

