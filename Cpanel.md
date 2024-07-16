# Serving On Cpanel

To zip NWN4 & not include anything ending with .git

```
zip -r nags-with-notions4.zip nags-with-notions4 -x '*.git*'

```

[Cpanel](https://account.register365.com/)

* Click on public_html
* Select & delete all content
* Upload zip file
* Open NWN4 folder
* Select all & move to public_html
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/b55aa3ba-0d7c-4009-bed4-8d8ac94b2526)

Go to [NWN](http://nagswithnotions.ie/)

### Cpanel Tools Terminal & Git

This is the response re getting a terminal 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/f2b76cd1-f267-474b-99e8-446d74381e77)

Response re getting git version control
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/9b1fa266-dd73-44c9-89e6-ee7048acfbc3)

## Adding SSL

Following [this](https://youtu.be/tGjhA8hwRDA?si=BvvSKwmHH7RLIxKQ)
Need to get a SSL cert first. Going to use this [Web Host Tutorials vid](https://youtu.be/ZuumiiKC1NA?si=ZBc5mXj1BfFeH8oH)
Using [zerossl.com](https://app.zerossl.com/)
Using this [medium article](https://app.zerossl.com/certificate/verify/cb644df16d89e4ef86d1e827d782884a) to verify through HTTP file upload.

:tada:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/17a22149-be75-463f-99e1-c981780570bd)

:tada:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/22d11bae-69be-4e9d-83db-781d7d53fcee)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/a88472db-b8b2-444b-a7f4-9d6e9980f63a)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/4c2ef885-6c90-4f84-8915-e2fe77ec7303)

## Moving php/mysql to cpanel
![image](https://github.com/user-attachments/assets/f6e4b2ed-2897-4318-b3a5-24796677330f)

![image](https://github.com/user-attachments/assets/2788578a-a5fb-4fcf-aadf-c8155932523a)
password = 
```
Sunshine7!!
```

Database passed over to phpmyadmin
![image](https://github.com/user-attachments/assets/eccffe10-e377-4244-9e15-bd19b71a3a00)

Changes to cpanel conn_db.php
```
<?php  

$sname = "localhost";
$uname = "root";
$password = "Sunshine7!!";

$db_name = "ol5wws00_image_db";

$conn = mysqli_connect($sname, $uname, $password, $db_name);

if (!$conn) {
	echo "Connection failed!";
	exit();
}
```
password for root changed to = `Sunshine7!`

![image](https://github.com/user-attachments/assets/37d0ae94-3367-417b-a9b0-2f5f8b9d5d18)

Error no longer present for users.php
![image](https://github.com/user-attachments/assets/36df808f-84e2-40c1-a384-c4918ace3d4f)

view.php showing
![image](https://github.com/user-attachments/assets/b5a38617-10eb-46e9-bb4c-8d5b0802cb71)

🎉 
Images upload on cpanel
![image](https://github.com/user-attachments/assets/e85e4465-e12e-4b43-b155-90b24b679baf)

CRUD Working on authorisation
🎉 
![image](https://github.com/user-attachments/assets/31fcdf2b-2d03-44d3-a214-a6d5071a6a62)

🐛 Cpanel rendering upload.php on main page instead of index.html
![image](https://github.com/user-attachments/assets/6f720582-b364-4753-92a7-c65f22c16932)

Looks like I'll have to do something like this: [Moving site from root](https://support.cpanel.net/hc/en-us/articles/4408442754839-How-to-move-a-Wordpress-Site-out-of-the-document-root-without-changing-the-site-s-URL)

### Creating a .htaccess file

```
<IfModule mod_rewrite.c>
RewriteEngine on
RewriteCond %{HTTP_HOST} ^(www.)?$domain.tld$
RewriteCond %{REQUEST_URI} !^/$newfolder/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /$newfolder/$1
RewriteCond %{HTTP_HOST} ^(www.)?$domain.tld$
RewriteRule ^(/)?$ $newfolder/index.php [L] 
</IfModule>
```
🎉 
![image](https://github.com/user-attachments/assets/f895b9bf-67ed-417e-a974-8ecd2ff4828a)

Using this I could access the xampp version of mysql
```
cd /opt/lampp
```
```
./mysql -u root -p
```
password is `Sunshine7!!`

cpanel works again with this - when change password have to re-assign user to db again

```
<?php
    class crud{
        public static function conect()
        {
           try {
		   $con=new PDO('mysql:localhost=host; dbname=ol5wws00_crudsystem2','ol5wws00_root','Sunshine7!!');
		   return $con;
           } catch (PDOException $error1) {
                echo 'Something went wrong, with you conection!'.$error1->getMessage();
           }catch (Exception $error2){
                 echo 'Generic error!'.$error2->getMessage();
           }
        }
	public static function Selectdata()
	{
	    $data=array();
            $p=crud::conect()->prepare('SELECT * FROM crudtable');	
	    $p->execute();
	    $data=$p->fetchAll(PDO::FETCH_ASSOC);
	    return $data;
	}
	public static function delete($id)
	{
	    $p=crud::conect()->prepare('DELETE FROM crudtable WHERE id=:id');
	    $p->bindValue(':id',$id);
	    $p->execute();
	
	}
        public static function userDataPerId($id)
{
    $data=array();
    $p=crud::conect()->prepare('SELECT * FROM crudtable WHERE id=:id');
    $p->bindValue(':id',$id);
    $p->execute();
   $data=$p->fetch(PDO::FETCH_ASSOC);
   return $data;
}

    }
```
Moved images table to crudsystem2 db
![image](https://github.com/user-attachments/assets/1a15d38b-627b-458f-b9ac-cdadb7e2581e)


