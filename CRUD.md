# Common Commands
To run the xampp gui
```
sudo /opt/lampp/manager-linux-x64.run
```

# Adding Crud Functionality

Going to use [FidelTech](https://youtu.be/V0InsRBl_G4?si=dyVz0kNvCzRvY6tk)'s youtube video

Created a crud branch
Created signUp.php, login.php & connection.php in root folder

Several tutorials go to xampp
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/6c16bea4-2a15-43f4-8047-0a7fb3de5eaf)

## Installing xampp

index.php
![image](https://github.com/user-attachments/assets/6ed444e6-5bc1-4072-871f-8574eea5f5e5)


Using [How to install xampp on Ubuntu](https://phoenixnap.com/kb/how-to-install-xampp-on-ubuntu)

Installed net-tools

Get this error
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/89c45bf9-a042-4d5a-9895-f94c7beda167)

🎉 Removed all docker containers and Apache Server now runs

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/4a17a234-c03e-4da7-ae7b-9a6ee442fd8a)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/2378e5e6-816c-4557-ad7f-8af57d1b94d3)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/c001b745-ecf7-4720-ab65-fcdbcca02f50)

## Need to [create symlink between project & htdocs ](https://brettclapper.wordpress.com/2012/07/06/how-to-create-a-symbolic-link-to-htdocs-in-xampp-on-ubuntu/)

```
sudo ln -s ~/projects/nags-with-notions4 /opt/lampp/htdocs

```
This worked [xampp-access-forbidden-php](https://stackoverflow.com/questions/17816732/xampp-access-forbidden-php)
but getting page not found now 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/563d1979-d97a-48fc-8d69-1abf18dc3b1b)

Symlink to projects present but getting 403 permission errors
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/f1102ad8-5db4-48ab-abeb-612a8b471213)

This isn't working:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/a4837374-83af-45a9-ac3a-1bf840049af9)

Trying to restart apache

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/5583f3b3-30de-426a-9b83-47b214994c4c)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/9d566c86-3faf-4829-ad04-40b28bea673b)

I created a 'tests' folder in htdocs and this worked, so it's the symlink
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/74d3c141-2458-4374-b5e4-f3b6a06640c7)

🎉 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/64d42293-e8db-4933-b638-9ee670c3fc52)

```
sudo chown johnwalshe:johnwalshe /opt/lampp/htdocs
```

Changing the owner of the projects dir in the htdocs folder to 'johnwalshe' and in the 'etc/httpd.conf' file changing the User from daemon to johnwalshe appeared to fix the issue 

![image](https://github.com/user-attachments/assets/c11817bd-8a78-4a15-86d5-fee6b4793195)


![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/769c2735-934f-4868-bcba-9b16834d8edd)

This is where I got the httpd.conf solution 

[403 access error apache](https://stackoverflow.com/questions/60052142/macos-xampp-access-forbidden-error-403-you-dont-have-permission-to-access-the)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/20e5b84c-ad4d-4d4b-adfb-41fc6e9df92e)

To run the xampp gui
```
sudo /opt/lampp/manager-linux-x64.run
```
if apache doesn't run try turning down all docker containers
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/70658296-c3d3-4900-9e55-a461e0c15e73)

🎉 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/7eda4fc9-d6a5-4f8c-8441-202814aabc6c)

## signUP.php
```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>Sign Up</title>
</head>
<body>
	<div class="form">
	<form action="" method='post'>
            <input type='text' name="name" placeholder='Name'>
            <input type='text' name="lastName" placeholder='Last Name'>
            <input type='text' name="email" placeholder='Email'>
            <input type='text' name="password" placeholder='Password'>
            <input type='text' name="confiPassword" placeholder='Confirm Password'>
        </form>
        </div>
</body>
</html>
```
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/d0b0494e-b8ab-4754-9908-69ab6ce5312d)

SignUP
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/eb36a882-09ba-4be9-a5a7-37ff569a9ce1)

## Connecting to mysql
```
http://localhost/phpMyAdmin
```


![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/7a19927d-03b5-45a0-90fd-b2c9a4eb9843)


```
sudo chown -R root:root temp
```
Changed permissions to temp dir and get the following:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/a94d9004-89f7-4f41-a142-e4ee59ca2406)

From this reset mysql password [article](http://localhost/dashboard/docs/reset-mysql-password.html)
I changed the password 
```
/opt/lampp/bin/mysqladmin --user=root password 'new password'
```
Get this error now
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/6b8ad504-fd9b-47e3-93bf-939b305efdfc)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/2dbc5184-ae41-430e-aa51-6155d8028b64)

Went to config.inc.php and entered password:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/7efd3524-3c70-46bd-bbf3-59e078c069ad)

🎉 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/f85a90cc-710f-4456-b3ee-677bf11d937a)


Created CRUDsystem database
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/e122caf6-e1ec-41ff-8d6d-3637f3bacd30)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/d740b263-1bc1-40da-8c43-206dff648a10)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/e7c978ef-8822-411e-829b-b9dab2036c14)

PHP to connect to mysql
```
<?php

    class crud{
/* The static keyword is used to declare properties and methods of a class as static. Static properties and methods can be used without creating an instance of the class. You don't need to instantiate the class with 'new'. Use when inheritance isn't required.*/
        public static function connect()
        {
           try {
 /* The new keyword is used to create an object from a class. PDO (PHP Data Objects) is a built in PHP class used to make it easier
to interact with a database. With PDO you can issue queries or fetch data using the same functions on different databases
 */
		   $con=new PDO('mysql:localhost=host; dbname=ol5wws00_crudsystem2','root','Sunshine7!');
		   return $con;
/*
The PHP PDOException is a runtime exception that occurs when something goes wrong while using the PDO (PHP Data Objects) class or its related extensions.  */
           } catch (PDOException $error1) 
                echo 'Something went wrong, with you connection!'.$error1->getMessage();
           }catch (Exception $error2){
                 echo 'Generic error!'.$error2->getMessage();
           }
        }
	public static function Selectdata()
	{
/* An array is used so multiple values can be stored here in the one variable */
	    $data=array();
/*
the double colon, is a token that allows access to a constant, static property, or static method of a class or one of its parents.
'prepare' is a feature used to execute the same (or similar) SQL statements repeatedly with high efficiency.
*/
            $p=crud::connect()->prepare('SELECT * FROM crudtable');	
	    $p->execute();
	    $data=$p->fetchAll(PDO::FETCH_ASSOC);
	    return $data;
	}
	public static function delete($id)
	{
	    $p=crud::connect()->prepare('DELETE FROM crudtable WHERE id=:id');
	    $p->bindValue(':id',$id);
	    $p->execute();
	
	}
        public static function userDataPerId($id)
{
    $data=array();
    $p=crud::connect()->prepare('SELECT * FROM crudtable WHERE id=:id');
/* bindValue is used as a safety feature for placeholders when using prepare */
    $p->bindValue(':id',$id);
    $p->execute();
   $data=$p->fetch(PDO::FETCH_ASSOC);
   return $data;
}

    }

?>
```

[when use PDO or mysqli_connect?](https://www.w3schools.com/php/php_mysql_connect.asp#:~:text=Should%20I%20Use%20MySQLi%20or,only%20work%20with%20MySQL%20databases.)

Test to check connection in signUP.php
```
 <?php
        require('./connection.php');
        if (isset($_POST['signUP_button'])) {
	   echo 'It is working!';
	}

     ?>
```

🎉 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/31320d07-937a-4499-88ea-25f386f2e4da)

Getting this error:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/c3e7d93e-3bdc-44bb-822f-c506b1375e27)

Changed root password to default password. Screen shows empty now. 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/e602b807-56ee-45fd-ad1d-1f9de3886ff6)
🎉 Had incorrect table name
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/1b6f4c41-bb73-43a4-868b-815ca451fdd4)
Can see entry in phpMyAdmin
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/6ea98bc3-53f2-4c2b-b436-ce74109b8262)


🎉 Logged in successfully
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/322eef73-af8a-474d-a751-535ce8c0738d)

```
<?php
        require('./connection.php');
        if (isset($_POST['signUP_button'])) {
            $name=$_POST['name'];
            $lastName=$_POST['lastName'];
            $email=$_POST['email'];
            $password=$_POST['password'];
            $confPassword=$_POST['confiPassword'];
           if (!empty($_POST['name'])&& !empty($_POST['lastName'])&& !empty($_POST['email'])&&!empty($_POST['password'])) {
            if ($password== $confPassword) {
                $p=crud::conect()->prepare('INSERT INTO CRUDTables(name,lastName,email,pass) VALUES(:n,:l,:e,:p)');
                $p->bindValue(':n', $name);
                $p->bindValue(':l', $lastName);
                $p->bindValue(':e', $email);
                $p->bindValue(':p',$password);
                $p->execute();
                echo 'User added successfully!';
            }else{
                echo 'Password does not match!';
            }
           }
        }

    ?> 
```
🎉 Users display in table
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/fd695862-97bb-4dc6-86f0-1366862a6912)
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="./table.css">
    <title>Document</title>
</head>
<body>
   
    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Last Name</th>
                <th>Email</th>
                <th>Password</th>
                <th>Delete</th>
                <th>Edit</th>
            </tr>
        </thead>
        <tbody>
        <?php
        require('./connection.php');
            $p=crud::Selectdata();
            if (isset($_GET['id'])) {
                $id=$_GET['id'];
                $e=crud::delete($id);
            }
            if (count( $p)>0) {
                for ($i=0; $i < count( $p); $i++) { 
                   echo '<tr>';
                   foreach ( $p[$i] as $key => $value) {
                    if ($key!='id') {
                        echo '<td>'.$value.'</td>';
                    }
                    }
                    ?>

                    <td><a href="users.php?id=<?php echo $p[$i]['id'] ?>"><img src="./trash.svg" alt="" srcset=""></a></td>
                    <td><a href="upDate.php?id_up=<?php echo $p[$i]['id'] ?>"><img src="./edit.svg" alt="" srcset=""></a></td>
                    <?php
                    echo '</tr>';
                }
            }


    ?>
        </tbody>
    </table>
</body>
</html>
```
New users being added successfully
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/d2fa9862-750b-4c7a-89d2-182b109722f5)

<a target="_blank" href="https://icons8.com/icon/7837/trash">Trash</a> icon by <a target="_blank" href="https://icons8.com">Icons8</a>
🎉 Delete button working
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/9ddae139-c8dd-46ba-a2b1-a81883b44e26)
🎉 updated successfully
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/986d4da6-27c8-4139-87ce-a7ad9d9ca4b1)

:bug: Updating updates all names
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/aa12c06f-333b-449a-8ab8-da0e3113c9d9)

Data not rendering
![image](https://github.com/user-attachments/assets/adb99f21-dbd1-41bf-be18-adff06c0da8e)

The table name was incorrect in the update function.
Update form preloads now & updates name correctly
![image](https://github.com/user-attachments/assets/9fa76345-40c1-48a3-ade5-206088aca325)

🐛 #1932 - Table 'CRUDsystem.CRUDTables' doesn't exist in engine

![image](https://github.com/user-attachments/assets/697f68a4-8436-43dd-8bf3-373b546b7f02)

Attempting to delete CRUDsystem db
Get this error
![image](https://github.com/user-attachments/assets/0ea6ac21-15dd-451d-a467-e7c52cdd2df2)

when running mysql_upgrade I get this
![image](https://github.com/user-attachments/assets/b8882bbe-dd2f-44d3-9034-f960770bc32d)

As per this [mysql error upgrade](https://stackoverflow.com/questions/72829142/mysql-8-0-errors-how-to-run-mysql-upgrade) I ran
```
mysqld_upgrade --upgrade=FORCE
```
It then got this 
![image](https://github.com/user-attachments/assets/3748a29e-0c51-493b-bf02-8e48af86fb2d)

Changed the binlog.index permissions & get this:
![image](https://github.com/user-attachments/assets/c5815357-df29-4c00-8096-57f40aeeaf77)

This error now:
![image](https://github.com/user-attachments/assets/6cd6add5-1b6f-4d03-8538-379b4f944d5f)

There's an ibdata1 in /var/lib/mysql && in /opt/lampp/var/mysql

Get this error now:

![image](https://github.com/user-attachments/assets/2c3722e6-7471-4f43-b8dc-dd5d355c60f4)

changed server host from 'localhost' to 127.0.0.1 
![image](https://github.com/user-attachments/assets/09960af9-9683-412b-b59c-b9e6e71bac3f)

Used [remove mysql](https://askubuntu.com/questions/172514/how-do-i-uninstall-mysql) = i think I've a lampp version & a normal version and it's causing mix ups

Installed new version of phpmyadmin - old tables not there
![image](https://github.com/user-attachments/assets/69461107-3a58-4c3d-8b26-45a20692f6a7)

🎉 Working again
![image](https://github.com/user-attachments/assets/372b4d32-1acb-46d7-b37b-9fd966ba195d)

Needed to add update password to table & not just database to get it working again

Added image table to crud db
![image](https://github.com/user-attachments/assets/71ba3de5-36d3-4fd7-9a6c-c5c1a7c7fd7f)

Set upload.php & view.php to connection.php
Images uploading to 'uploads' folder
![image](https://github.com/user-attachments/assets/f04bd9e8-f7c0-40d0-8623-989a3aa5c210)
But not showing in views.php

When upload.php includes the db_conn db it redirects to views.php but this doesn't happen when using connection.php. 
I think this part is failing
![image](https://github.com/user-attachments/assets/3ada487f-704a-4b4e-96ed-562f9fceda3a)
I think it fails because mysqli_query doesn't work on PDO which connection.db uses

