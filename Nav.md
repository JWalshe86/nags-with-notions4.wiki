Both drop-downs not working

Bootstrap toggle drop down depends on bootstrap css, js & jquery
```
<!-- Bootstrap toggle dropdown depends on this css -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
```
```
<!-- Bootstrap toggle dropdown is dependent on this jquery link -->

<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
```
```
<!-- Bootstrap toggle dropdown is dependent on this js link -->

<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
```

nav code
```
<<nav class="navbar navbar-default" role="navigation">
  <!-- Brand and toggle get grouped for better mobile display -->
  <div class="navbar-header">
    <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1">
      <span class="sr-only">Toggle navigation</span>
      <span class="icon-bar"></span>
      <span class="icon-bar"></span>
      <span class="icon-bar"></span>
    </button>
    <a class="navbar-brand" href="#">Nags With Notions</a>
  </div>

  <!-- Collect the nav links, forms, and other content for toggling -->
  <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
    <ul class="nav navbar-nav">
      <li class="active"><a href="#">Menu</a></li>
      <li><a href="php/index.php">Gallery</a></li>
    </ul>
</nav>
```
With the 3 cdn's & this basic nav code the nav toggle dropdown works in a php file
![image](https://github.com/user-attachments/assets/4ec1c117-1109-4fc0-ad99-85eee9b67248)
