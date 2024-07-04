# Setting up email functionality

Going to start by following [this youtube clip](https://youtu.be/r4RQ38EoLds?si=372nRho4flxfgjip)

Add this form taken from [formsubmit.co](https://formsubmit.co/)
```
<form action="https://formsubmit.co/your@email.com" method="POST">
     <input type="text" name="name" required>
     <input type="email" name="email" required>
     <button type="submit">Send</button>
</form>
```
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/38ad6c16-b4fe-482a-9bf1-103564525c39)

Created a thank you page for when the user submits a form

```
 <input type="hidden" name="_next" value="http://nagswithnotions.ie/templates/thankyou.html">  
```

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/15781dc8-cf9d-4a4f-b28a-5259c48d5496)

On live site
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/4c40bea0-f9a8-4a44-a274-2b70bf08c098)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/a3eb9a06-5b05-4012-af83-28475ec9d31c)

:tada:
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/5bc8a5e0-cfdb-4988-804f-d21f26c7505d)

## Creating Email form

Taking the code below from [bootstrap forms](https://getbootstrap.com/docs/4.3/components/forms/)
```
<form>
  <div class="form-group">
    <label for="exampleInputEmail1">Email address</label>
    <input type="email" class="form-control" id="exampleInputEmail1" aria-describedby="emailHelp" placeholder="Enter email">
    <small id="emailHelp" class="form-text text-muted">We'll never share your email with anyone else.</small>
  </div>
  <div class="form-group">
    <label for="exampleInputPassword1">Password</label>
    <input type="password" class="form-control" id="exampleInputPassword1" placeholder="Password">
  </div>
  <div class="form-group form-check">
    <input type="checkbox" class="form-check-input" id="exampleCheck1">
    <label class="form-check-label" for="exampleCheck1">Check me out</label>
  </div>
  <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

Remove & edit some pieces:
```
<form action="https://formsubmit.co/hello@nagswithnotions.com" method="POST">
  <div class="form-group">
    <label for="exampleInputEmail1">Email address</label>
    <input type="email" class="form-control" id="exampleInputEmail1" aria-describedby="emailHelp" placeholder="Enter email">
    <small id="emailHelp" class="form-text text-muted">We'll never share your email with anyone else.</small>
  </div>
  <div class="form-group">
    <label for="exampleFormControlTextarea1">Example textarea</label>
    <textarea class="form-control" id="exampleFormControlTextarea1" rows="3"></textarea>
  </div>
  <button type="submit" class="btn btn-primary">Submit</button>
  <input type="hidden" name="_subject" value="New email woooo!">
  <input type="hidden" name="_next" value="http://nagswithnotions.ie/templates/thankyou.html"> 
</form>
```
May need to do this as form is too wide
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/80fb1292-82e8-4d89-bfcc-036f7f9be76e)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/53970f5e-ecae-4d13-8f2a-fffe02298e65)

Using a container appears to have centered form

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/d018294a-d9e4-472f-aa0b-cb65c0a33e7e)

![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/44b8dca8-b8c4-405d-8bed-24402970984b)

Some extra css on the container appears to have centered it 
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/ee3fefe1-6581-4a65-8831-27bc253e381c)


![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/1bc9e070-5dca-4b33-af56-fbc6b2220e44)
