# Bug - Images not centered on mobile screen
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/d0b98670-e59f-4836-a978-251ae19f738a)

# [Bootstrap Cards](https://getbootstrap.com/docs/4.0/components/card/)

Using Card Decks:
```
<div class="card-deck">
  <div class="card">
    <img class="card-img-top" src="..." alt="Card image cap">
    <div class="card-body">
      <h5 class="card-title">Card title</h5>
      <p class="card-text">This is a longer card with supporting text below as a natural lead-in to additional content. This content is a little bit longer.</p>
      <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
    </div>
  </div>
  <div class="card">
    <img class="card-img-top" src="..." alt="Card image cap">
    <div class="card-body">
      <h5 class="card-title">Card title</h5>
      <p class="card-text">This card has supporting text below as a natural lead-in to additional content.</p>
      <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
    </div>
  </div>
  <div class="card">
    <img class="card-img-top" src="..." alt="Card image cap">
    <div class="card-body">
      <h5 class="card-title">Card title</h5>
      <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
      <p class="card-text"><small class="text-muted">Last updated 3 mins ago</small></p>
    </div>
  </div>
</div>
```
### Using img-responsiveness class

Took this code from [stackoverflow_answer](https://stackoverflow.com/questions/16466240/adjusting-and-image-size-to-fit-a-div-with-bootstrap):

```
<div class="container">
    <div class="col-md-4 px-0">
        <img src="images/food1.jpg" class="img-fluid">
    </div>
</div>
```
img-fluid didn't work but `img-responsive` did. This is because I'm using bootstrap 3.4.1
looks much better
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/35d2447c-6b19-4208-9c87-4440f9781270)

All images looking better on mobile 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/e0156efb-507b-4d21-8130-9b3b322c9ab3)
Code: 
```
<div class="card-deck">
  <div class="container">
     <div class="col-md-4" style="padding-left: 0px;  padding-right: 0px;">
        <img src="media/margherita-for-mares.jpg" alt="Card image cap" class='img-responsive'>
        <h5 class="card-title">Card title</h5>
        <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
     </div>
   </div>
  <div class="container">
     <div class="col-md-4" style="padding-left: 0px;  padding-right: 0px;">
        <img src="media/no-animals-here-resized.jpg" alt="Card image cap" class='img-responsive'>
        <h5 class="card-title">Card title</h5>
        <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
     </div>
   </div>
  <div class="container">
     <div class="col-md-4" style="padding-left: 0px;  padding-right: 0px;">
        <img src="media/pony_soprano.jpg" alt="Card image cap" class='img-responsive'>
        <h5 class="card-title">Card title</h5>
        <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
     </div>
   </div>
  <div class="container">
     <div class="col-md-4" style="padding-left: 0px;  padding-right: 0px;">
        <img src="media/feeling_blue.jpg" alt="Card image cap" class='img-responsive'>
        <h5 class="card-title">Card title</h5>
        <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
     </div>
   </div>
  <div class="container">
     <div class="col-md-4" style="padding-left: 0px;  padding-right: 0px;">
        <img src="media/horse-to-france.jpg" alt="Card image cap" class='img-responsive'>
        <h5 class="card-title">Card title</h5>
        <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
     </div>
   </div>
  <div class="container">
     <div class="col-md-4" style="padding-left: 0px;  padding-right: 0px;">
        <img src="media/sauces.jpg" alt="Card image cap" class='img-responsive'>
        <h5 class="card-title">Card title</h5>
        <p class="card-text">This is a wider card with supporting text below as a natural lead-in to additional content. This card has even longer content than the first to show that equal height action.</p>
     </div>
   </div>
</div>

```
Going to adapt the following video into the img cards [bootstrap responsive cards](https://youtu.be/PwEvMY7nnY8?si=xv4UgayPqfq3inU2)

* Wrapping all content in a container div to make it responsive
* Wrap all the columns in a row
* Used [imagy.app](https://imagy.app/image-aspect-ratio-changer/) to make all images 2:3 ratio
* Had to change img class back from card-img-top to img-responsive
* Setting class="col-lg-4 col-12 col-md-6" for each card made them responsive on all screens
* Used g for gutter in row to create space between cards `<div class="row g-3">`

Need to resize 3 of the images
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/2c3badab-3581-4289-86cf-b6d68bc5da9b)

Resized the images
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/f1285590-79bb-4d80-ac87-078f22c88913)

3 images are blurry though
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/c8ecaf54-479b-44ef-bb91-d68927138400)

Better on mobile
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/2708b7ff-098e-47e5-bf70-01e78407cbc6)

Removed blurry images
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/a226babb-b1f0-4c8e-bd60-445cba41890c)


## Insert images using mysql

Going to try [insert images to MYSQL](https://youtu.be/onu3w8kqASU?si=bAiZjMxPC4T37OR3)

This is the db_conn.php code: 
```
<?php  

$sname = "localhost";
$uname = "root";
$password = "Sunshine7!";

$db_name = "ol5wws00_image_db";

/* The mysqli_connect() function establishes a connection with MySQL server and returns the connection as an object.
*/
$conn = mysqli_connect($sname, $uname, $password, $db_name);

if (!$conn) {
	echo "Connection failed!";
	exit();
}
```
[when use PDO or mysqli_connect?](https://www.w3schools.com/php/php_mysql_connect.asp#:~:text=Should%20I%20Use%20MySQLi%20or,only%20work%20with%20MySQL%20databases.)

Test for upload with upload.php works
![image](https://github.com/user-attachments/assets/2a5330e1-6130-4e5b-84d3-3d9958f44321)

![image](https://github.com/user-attachments/assets/3e7c8f12-2e71-4441-927a-c6448a55e95b)
![image](https://github.com/user-attachments/assets/102b1b6c-5f7f-4029-b0f5-327ada23f940)

![image](https://github.com/user-attachments/assets/98bffe8b-7ceb-4d30-9138-721d55f914a7)

🎉 Image uploads successfully
![image](https://github.com/user-attachments/assets/2319523e-15e0-44e0-a608-2e6b744e0478)

Created test_db
![image](https://github.com/user-attachments/assets/11f8bd82-e5ce-41ad-aedb-8c5ebd29970d)
Table
![image](https://github.com/user-attachments/assets/ac1f4218-04af-4253-8e1c-51e095a4bcda)

![image](https://github.com/user-attachments/assets/bd2e568c-3e60-4f2d-8d6d-60a285c78339)

🐛 Locked self out of phpmyadin: generated change password for root & couldn't recall password generated & uninstalled LAMPP

Reinstalled XAMPP
![image](https://github.com/user-attachments/assets/fac57411-533a-4c2c-a9fd-8b7975d7bfb8)

Back in:
![image](https://github.com/user-attachments/assets/9e8e2586-f736-49b2-bbe7-30f9735aa9c8)

DBs still there
![image](https://github.com/user-attachments/assets/994e45a4-6439-427e-8cbf-5ba9e2b1a80e)

🎉 Back working for CRUD
![image](https://github.com/user-attachments/assets/42aa5e7e-79ed-4e72-bed3-cb07676b901d)

Get root permissions error
![image](https://github.com/user-attachments/assets/7766861d-4dea-41f9-a7e7-507a68514511)

Getting this error now:
![image](https://github.com/user-attachments/assets/1a1e9390-c260-4958-aacd-adbe4ef7195a)

Images uploading again:
![image](https://github.com/user-attachments/assets/649411da-f7e8-4ebf-b041-1e60b0f3d135)

Changed root password to `Sunshine7!` and set password to `Sunshine7!` in db_conn.php
Get this error
![image](https://github.com/user-attachments/assets/513f112c-1348-4c6e-8c46-abe9da3bef4e)
I had the image table spelt incorrectly
🎉 
![image](https://github.com/user-attachments/assets/3fbc27a5-a5c1-4d87-8bc7-941e8efa4b88)

![image](https://github.com/user-attachments/assets/b7e3a547-81ad-4344-92b4-7a4377334a3a)

## connect & query mysql

[PDO to mysqli_connect](https://stackoverflow.com/questions/65142323/how-to-convert-mysql-code-into-pdo-statement)

Set upload.php & view.php to connection.php
Images uploading to 'uploads' folder
![image](https://github.com/user-attachments/assets/f04bd9e8-f7c0-40d0-8623-989a3aa5c210)
But not showing in views.php

When upload.php includes the db_conn db it redirects to views.php but this doesn't happen when using connection.php. 
I think this part is failing
![image](https://github.com/user-attachments/assets/3ada487f-704a-4b4e-96ed-562f9fceda3a)
I think it fails because mysqli_query doesn't work on PDO which connection.db uses

### [Upload images using PDO](https://youtu.be/suwSV1EIerk?si=42iVut3_dVebWYkq)

```
CREATE TABLE `users` (
`id` INT( 5 ) NOT NULL AUTO_INCREMENT PRIMARY KEY ,
`image` VARCHAR( 25 ) NOT NULL
)
```

Image uploaded successfully to uploads file

```
<table border="2">
<tr>
<th>ID</th>
<th>Image</th>
</tr>
<?php
include "connect.php";
$select = $con->prepare("SELECT * FROM users ");
$select->setFetchMode(PDO::FETCH_ASSOC);
$select->execute();
while($data=$select->fetch()){
?><tr>
<td><?php echo $data['id']; ?></td>
<td><img src="uploads/<?php echo $data['image']; ?>" width="100" height="100"></td>
<?php
}?>
</tr></table>
<a href="index.php">Add new image</a>
```

only uploading one image & select.php doesn't work

Images upload 
![image](https://github.com/user-attachments/assets/117769b3-e2c9-40a5-9bd2-aca6cea9f84e)#
Only upload with: 
```
<?php

try{
$con = new PDO ("mysql:host=localhost;dbname=imageupload","root",""); 
$con->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
echo "connected";
}
catch(PDOException $e)
{
echo "error:".$e->getMessage(); 
}

?>
```
Both tables work in same db
🎉 
![image](https://github.com/user-attachments/assets/cc47f374-923a-41e3-9c02-2b8115aafe01)

## Superuser ability to add images

This code selects only passwords with the value 'test'
```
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
                        if ($value == 'test'){
                        echo '<td>'.$value.'</td>';
                          }
                    }
                    ?>
```
may look into [checking if user is logged in](https://stackoverflow.com/questions/1545357/how-can-i-check-if-a-user-is-logged-in-in-php)
🎉 Session login messaged displayed
![image](https://github.com/user-attachments/assets/a10bacf0-b36f-4efe-8afb-dcef16b491ae)
closed sessiong using `google chromes - inspect - application - cookies - https://localhost - phpSESSID - delete`
![image](https://github.com/user-attachments/assets/f43e346c-87b4-448a-86a5-0eaf7eb35bb1)

```
<?php
session_start();

          if (isset($_SESSION['loggedin']) && $_SESSION['loggedin'] == true) {
               echo "Welcome to the member's area, " . htmlspecialchars($_SESSION['name']) . "!";
          } else {
              echo "Please log in first to see this page.";
               }
      $url = "index.php";
      echo "<a href='$url'>Add new Image</a>";
    ?>
```

🎉 got upload image btn working in php code using echo to print out html
![image](https://github.com/user-attachments/assets/2f7f4f0a-e5ed-43b9-b8ea-70b62f5da1e1)

![image](https://github.com/user-attachments/assets/248ff4b9-d987-444d-a27f-caa43dd3fa2c)



Used [How to add a href link in php](https://medium.com/@brajagopal.tripathi/how-to-add-a-href-link-in-php-bc1fe3501fa6)

```
$url = "https://www.google.com/";

```


```
echo "<a href='$url'>Google</a>";
```
This produces html output 

![image](https://github.com/user-attachments/assets/c1e8d3b0-e072-4f05-a74e-6c3b2b6e547e)

### Image gallery with mysqli

Going to make [image gallery using mysqli](https://youtu.be/J8VFDySPVWk?si=ZMNuWzGtdt0FdINP) instead- shows had to create dynamic images with bootstrap

All CDNS appear to work in index.html

Modal presents on screen

![image](https://github.com/user-attachments/assets/abcebaa8-9170-4c3b-94d3-2bd32c54a4d4)

Connected successfully
![image](https://github.com/user-attachments/assets/d607e6d6-b535-4135-9032-a3e297058fa0)

Converter function works on chrome but not microsoft internet
![image](https://github.com/user-attachments/assets/fec098ff-0d1f-4392-b5ed-488a7fec05e0)
Gives a chrome extension invalid error
![image](https://github.com/user-attachments/assets/28f4530c-808f-471f-a5d9-3c12cddd3872)
```
$(function() {
 
      // Validate image in client side
      $("#image_upload").change(function (e) {
         let file_ext = $(this).val().split(".").pop().toLowerCase();
         let allowed_ext = ["jpg", "jpeg", "png"];
         let file_size = this.files[0].size;
 
         if(allowed_ext.includes(file_ext)){
            if(file_size <= 1000000){
              let url = window.URL.createObjectURL(this.files[0]);
              $("#preview_image").html(`<img src="${url}" class="img-fluid img-thumbnail">`);
           }

        }
     });
 });               
```


Image preview working
![image](https://github.com/user-attachments/assets/02279935-01ce-454d-b174-b3bc8139cc14)

Image size too big working & upload button disabled
![image](https://github.com/user-attachments/assets/a9f4c217-d00a-450e-9e9e-3f61ffa3274c)

Error message for incorrect img types working
![image](https://github.com/user-attachments/assets/e8ca06b6-e1b4-41cc-a781-76fb691988ba)

Array data associated to image displays
![image](https://github.com/user-attachments/assets/50bea384-e549-4f80-9881-33528d7de756)

🎉 Images uploading to db & uploads folder
![image](https://github.com/user-attachments/assets/425be780-2258-45c0-857b-f3d59dca3b89)
![image](https://github.com/user-attachments/assets/61b255e7-1d2b-4771-8892-1d3c2b74a51c)


![image](https://github.com/user-attachments/assets/d3c8598a-05a7-436c-a5f5-d53a1158161d)

Progress bar working
![image](https://github.com/user-attachments/assets/804fe826-59ad-4825-9817-7712ad14ea63)

Ajax testing successfull
![image](https://github.com/user-attachments/assets/af678ee0-2062-4010-86d5-89e22162cde5)

fetch_all_images function gathering all the images data 
![image](https://github.com/user-attachments/assets/b5e6c66e-50d0-4ad1-828a-f3b33f4a2879)

wrapped image output in html
![image](https://github.com/user-attachments/assets/22ced80f-fa69-49c4-8852-dd8bb7d07c00)

All images uploading successfully
![image](https://github.com/user-attachments/assets/baff68f3-4e71-4607-89bd-46f042ebe319)

Modal presents
![image](https://github.com/user-attachments/assets/589400bf-8057-4aad-b0f2-cced0a028ad5)

Image object info shows on click
![image](https://github.com/user-attachments/assets/624bb080-b85e-4876-8877-b2660a4c92a5)

Modal pops up with image on click
![image](https://github.com/user-attachments/assets/1f87b3fe-1853-478f-a807-4c41de49a1f6)

Change image modal presents
![image](https://github.com/user-attachments/assets/319dd3c3-dbc6-4af2-994b-480c75e880be)

Ajax response for edit image data successful
![image](https://github.com/user-attachments/assets/d783c38f-311c-4aac-ae72-0c6d15da3999)

Previous values on edit present
![image](https://github.com/user-attachments/assets/cb8e19f2-a48a-4fd9-80bf-67b91279ea9f)

Change images array displaying - old & new img data
![image](https://github.com/user-attachments/assets/802f443e-fdec-4959-a90e-37ca156ad769)

🎉 
Image updated successfully
![image](https://github.com/user-attachments/assets/b5c8f79a-b3dc-4205-94c1-3b6b9f8f012d)

```
// Remove image ajax request
	
	$(".remove_image").click(function (e){
          e.preventDefault();
	  let id = $(this).attr('data-id');
          let img_url = $("#set_image").attr("src");
	  $.ajax({
            url: 'action.php',
            method: 'post',
            data: { id:id, img_url:img_url, remove_image:1 },
            success:function(response){
	      image_modal.hide();
	      fetchAllImages();
	      $("#delete_image_alert").html(response);
	    },
	  });
	});
```

```
// Handle remove image ajax request
   if(isset($_POST['remove_image'])){
     $id = $_POST['id'];
     $img_url = $_POST['img_url'];

     if($db->removeImage($id)){
       unlink($img_url);
       echo $util->showMessage('success','Image deleted successfully!');
     }else{
        echo $util->showMessage('danger', 'Something went wrong!');
     }

   }  
```
```
In Database.php
// Delete image method
  public function removeImage($id){
    $sql = 'DELETE FROM gallery WHERE id = :id';
    $stmt = $this->conn->prepare($sql);
    $stmt->execute(['id' => $id]);
    return true;
  }
  }
```


🎉 Image deleted successfully
![image](https://github.com/user-attachments/assets/11b383ed-50e3-4d0b-b81c-2cb86c91ca41)

🎉 Image crud functionality working on deployed cpanel site


