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

Updated bootstrap & img-fluid now works

