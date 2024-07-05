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
