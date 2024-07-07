CSS Hero image spreading 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/609826ee-4888-443e-a3ae-9d8e476c7d2f)

I implemented everything from this code pen. It uses Bootstrap 5, js, css & the jumbotron class
https://codepen.io/eversionsystems/pen/YOmqdj

I created a main.html in the templates folder. I then included this in the index.html & wrapped it with the body element.
```
<div class="jumbotron jumbotron-fluid">
  <div class="container">
    <h1 class="display-4">Fluid jumbotron</h1>
    <p>This is a modified jumbotron that occupies the entire horizontal space of its parent.</p>
  </div>
</div>
```
I added the javascript to this main.html page
```
.jumbotron {
  color: white;
  background-image: url("https://images.unsplash.com/photo-1438109491414-7198515b166b?q=80&fm=jpg&s=cbdabf7a79c087a0b060670a6d79726c");
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
  height: 100vh;
```
I created a seperate main.css
```
$(".jumbotron").css({ height: $(window).height() + "px" });

$(window).on("resize", function() {
  $(".jumbotron").css({ height: $(window).height() + "px" });
});
```
Looks better now. Set the margin bottomp to 0px for the default bootstrap css. 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/11b8e25d-cb0a-4f43-8707-bd0901aa4df5)

Need to move hero-img more to the right on small screen

Used a media query and shifted the background img with the following code
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/0d0cd32e-99f4-4280-a559-679b4198991e)

Looks okay


![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/c66f1d2b-24c9-4814-9838-268270885081)

Added a darker background to text & some curvature
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/7ecac2f4-1cef-4b6d-8f7b-725bd2d89ad1)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/c5204d02-30cb-40dc-ace4-9186d08141e8)

Going to try this bootstrap hero image [Bootstrap Hero Section](https://youtu.be/pEwA4-Mmnj8?si=2GkeI4PneBIwArrS)

Doesn't look great wide screen
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/1fc8f827-0eaa-4c12-99c4-f6b285e11bb5)

This is the code. I think the originals better.
```
<header id='header1' class='p-4 my-2 rounded-3 container'>
     <h1 class='display-5 fw-bold'>Pizzas</h1>
      <p class='col lead'>Sourdough pizza from Meaths finest producers. Available for hire. Perfect addition for any event. </p>
    <button id='btn' class='btn btn-dark btn-lg' type="button">Book Here</button>
</header>
```
Back to original
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/d33558e1-f34f-402a-a8da-33d9dd977aa7)
Going to follow this [youtube](https://www.youtube.com/watch?v=6KSKn9xIxUQ)

I think this looks better
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/085796d7-86b8-4e1f-a29e-82cd2b5261a5)

After adding different html & css to top of header
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/1c2a1a35-09da-4bd8-8dc0-45c3330ece42)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/50e1285f-eba3-49f1-8a17-79564eb46a2f)

New code: 
```
<header>
<nav>
<ul>
<li><a href="#">Home</a></li>
<li><a href="#">Events</a></li>
<li><a href="#">Images</a></li>
</ul>
<h1 class='logo'>NWN</h1>
</nav>


<main>
<div class='container'>
	<img src="../media/hero-image-horsebox.jpg" alt="image of horsebox">
	<div class="hero-text">
          <h1>Your perfect pizza experience</h1>
	  <p>Indulge in sourdough pizzas made from Meath's finest
	  producers. Crafted with passion, cooked to perfection!
	  Available for hire.</p>
	</div>
</div>
</main>
</header>


<style>
body > div:nth-child(1) > header > nav{
   display: flex;
   justify-content: space-between;
   align-items: center;
   height: 64px;
   margin-left: 50px;
   margin-right: 50px;
}

body > div:nth-child(1) > header > nav ul{ 
   display: flex;
   order: 2;
   list-style-type: none;
}

body > div:nth-child(1) > header > nav ul a{
    color: #0000000;
    font-size: 1.6rem;
    margin-left: 2rem;
    text-decoration: none;
    color: black;
} 

.container{
  height: 600px;
  padding: 20px;
  margin-left: 40px;
  margin-right: 40px;
  display: flex;
  flex-direction: row-reverse;
  justify-content: space-between;
  align-items: center;
  gap: 40px;
}

.log{
   order: 1;
   font-size: 2rem;
   font-weight: 800;
}

body > div:nth-child(1) > header > main > div > img{
  width: 100%;
  height: 500px;
}

</style>
```
Moving back 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/63c1179f-8c90-4b84-a7a8-9bc519ba1d59)

Split screen image working now using bootstrap - no issues with other containers
Used 'mix and match' from [bootstrap](https://getbootstrap.com/docs/4.1/layout/grid/)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/b253c214-9926-4b48-8b62-5e87a19d0525)

```
<div class="jumbotron jumbotron-fluid">
  <div class="container p-4 my-2 rounded-3">
    <h1 class="display-4 fw-bold">Sourdough Pizzas</h1>
    <p class='col lead'>Available for hire. A perfect addition to your special event</p>
     <button id='btn' class='btn btn-lg' type="button">Book Here</button>
  </div>
</div>

<link rel="stylesheet" href="static/css/main.css">

<script>
$(".jumbotron").css({ height: $(window).height() + "px" });

$(window).on("resize", function() {
  $(".jumbotron").css({ height: $(window).height() + "px" });
});


</script>
```
