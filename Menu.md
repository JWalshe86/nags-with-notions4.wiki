Template taken from [codepen](https://codepen.io/noirsociety/pen/GRLozxg)

### 🐛  The js wouldn't work and I removed the css

HTML
```
<main>
  <h1>MENU</h1>
  <nav>
    <button class='active' data-tag='all'>All</button>
    <button data-tag='apetizers'>Apetizers</button>
    <button data-tag='entries'>Entries</button>
    <button data-tag='desserts'>Desserts</button>
    <button data-tag='drinks'>Drinks</button>
  </nav>
  <ul class='menu'>
    <li class='item' data-type='desserts'>
      <img src='https://images.unsplash.com/photo-1588685232180-8bb64cb4837a?q=80&w=2250&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Chocolate Ice Cream</h2>
      <p>Creamy rich cholcoate ice cream with a sprinkle of nuts and fruits</p>
    </li>
    <li class='item' data-type='drinks'>
      <img src='https://images.unsplash.com/photo-1566633806327-68e152aaf26d?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Classic Pilsner</h2>
      <p>A pale lager with a crisp, refreshing taste that's lightly hopped</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1473093295043-cdd812d0e601?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Pesto Pasta</h2>
      <p>Freshly made Pesto pasta with sliced tomatoes</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1615865417491-9941019fbc00?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Vegetarian Delight</h2>
      <p>Cooked rice with quinoa salad, pinto beans, and asparagus</p>
    </li>
    <li class='item' data-type='apetizers'>
      <img src='https://images.unsplash.com/photo-1607532941433-304659e8198a?q=80&w=2278&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>House Salad</h2>
      <p>Fresh local vegetables pair with homemade sausages</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1569058242252-623df46b5025?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Coconut Rice</h2>
      <p>Indonesian coconut rice pair with fried pork, boiled eggs and cucumber</p>
    </li>
    <li class='item' data-type='apetizers'>
      <img src='https://images.unsplash.com/photo-1600845285511-12d222278dc9?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Pumpkin Soup</h2>
      <p>Homemade pumpkin soup with pumpkin seeds and blue cheese</p>
    </li>
    <li class='item' data-type='apetizers'>
      <img src='https://images.unsplash.com/photo-1553881781-4c55163dc5fd?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Tomato Soup</h2>
      <p>Slow cooked tomato soup with a side of classic Dutch bread</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1490990813269-10586274747f?q=80&w=2511&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Mississipi Gumbo</h2>
      <p>Southern cajun flavored gumbo with shrimps and a slice of garlic bread</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1644704265419-96ddaf628e71?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Porterhouse Special</h2>
      <p>Succulent porterhouse steak with a side of mashed potato and brocoli</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://plus.unsplash.com/premium_photo-1695055513584-e79902a77962?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Jamaican Chicken</h2>
      <p>Exotic Jamaican chicken pair with mango salad, rice and peas</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1614597134736-a8e0616933d5?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Classic Pork Chop</h2>
      <p>Succluently grilled pork chop pair with garlic fries</p>
    </li>
    <li class='item' data-type='desserts'>
      <img src='https://images.unsplash.com/photo-1557799852-67fdf88b1b01?q=80&w=2487&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Rose Pudding</h2>
      <p>Rose flavor tapioca pudding</p>
    </li>
    <li class='item' data-type='apetizers'>
      <img src='https://images.unsplash.com/photo-1695712641569-05eee7b37b6d?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Spring Rolls</h2>
      <p>Indonesian style spring roll fill with carrots, celery, and shrimp</p>
    </li>
    <li class='item' data-type='desserts'>
      <img src='https://images.unsplash.com/photo-1567327613485-fbc7bf196198?q=80&w=2487&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Blueberry Cheese Cake</h2>
      <p>Rich creamy melt in your mouth blueberry cheese cake</p>
    </li>
    <li class='item' data-type='drinks'>
      <img src='https://images.unsplash.com/photo-1618799805265-4f27cb61ede9?q=80&w=2535&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Lemonade</h2>
      <p>Freshly squeeze lemonade with dash of honey</p>
    </li>
    <li class='item' data-type='desserts'>
      <img src='https://images.unsplash.com/photo-1587314168485-3236d6710814?q=80&w=2278&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Strawberry Banana Crepe</h2>
      <p>Classic souther strawberry banana crepe</p>
    </li>
    <li class='item' data-type='apetizers'>
      <img src='https://images.unsplash.com/photo-1560684352-8497838a2229?q=80&w=2256&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Clam Chowder</h2>
      <p>Classic New England cleam chowder</p>
    </li>
    <li class='item' data-type='entries'>
      <img src='https://images.unsplash.com/photo-1514326640560-7d063ef2aed5?q=80&w=2360&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Grilled Salmon</h2>
      <p>Freshly grilled salmon with side of beets salad, caramel carrots, and garlic sauce</p>
    </li>
    <li class='item' data-type='drinks'>
      <img src='https://images.unsplash.com/photo-1504630083234-14187a9df0f5?q=80&w=2340&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D'>
      <h2>Expresso</h2>
      <p>Classic freshly grounded Italian expresso</p>
    </li>
  </ul>
</main>
```

CSS
```
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body { padding: 2rem; }

main {
  display: grid;
  gap: 1.5rem;
  font: 0.75rem/1.6 helvetica,sans-serif;

  & h1 {
    font-family: 'arial-black';
  }
}

nav {
  display: flex;
  align-items: start;
  flex-direction: column;
  gap: 0.7rem;

  & button {
    border: none;
    background-color: transparent;
    font-size: 0.75rem;
    cursor: pointer;
    color: rgba(0,0,0,0.7);
  }
}

.active {
  font-weight: 900;
  color: black;
}

.menu {
  list-style-type: none;
  display: grid;
  grid-template-columns: repeat(auto-fill,minmax(250px,1fr));
  gap: 1.5rem;

  & li {
    & img {
      width: 100%;
      aspect-ratio: 1;
      object-fit: cover;
      box-shadow: 0 0 8px rgba(0,0,0,0.1);
      border-radius: 0.25rem;
    }

    & h2 {
      color: rgba(0,0,0,0.7);
      font-size: 0.9rem;
      margin: 0.25rem 0;
    }

    & p {
      color: rgba(0,0,0,0.35);
    }
  }
}

.hide { display: none; }

::view-transition-group(*) { animation-duration: 0.5s; }
```

Javascript
```
const items = document.querySelectorAll('.item');

function insertViewTransitionName() {
  items.forEach((item,i) => {
    item.style.viewTransitionName = `item-${i++}`;
  });
}

function updateBtn(btn) {
  document.querySelector('.active').classList.remove('active');
  btn.classList.add('active');
}

const resetMenu = () => items.forEach((item) => item.classList.remove('hide'));

function updateMenu(tag) {
  resetMenu();
  items.forEach((item) => {
    if (item.dataset.type !== tag && tag !== 'all') {
      item.classList.add('hide');
    }
  })
}

function activate(e) {
  updateMenu(e.target.dataset.tag);
  updateBtn(e.target)
}

function init(e) {
  if (!e.target.matches('button')) return;
  insertViewTransitionName();
  !document.startViewTransition
    ? activate(e)
    : document.startViewTransition(() => activate(e));
}

window.addEventListener('click',init,false);

```
Looks well on desktop
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/a5f02a4c-49f4-4178-a90e-4cbb02610b6f)

Looks well on mobile
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/c267e7c6-655b-4d6e-87e8-833b389fbbf3)

## Menu Text
Taken from [Original NWN](https://github.com/JWalshe86/nags-with-notions/blob/main/menu.html)

```
<div class="menus">
                <div class="menu-items">
                    <div class="menu-title">Pizzas</div>
                    <div class="single-menu">
                        <span>€14</span>
                        <img src="./assets/images/mozzerela-pizza-400px.jpg" alt="image of Pepperoni pizza">
                        <h4>Pony Soprano</h4>
                        <p>Sourdough Base, Tomato Sauce, Mozzorella, Wooded Pig Pepperoni <br> Garlic Oil & Fresh
                            Rockets <i>(G) (D)</i></p>
                    </div>
                    <div class="single-menu">
                        <span>€14</span>
                        <img src="./assets/images/blue-cheese-400px.jpg" alt="image of Pepperoni pizza">
                        <h4>Feeling a Little Blue</h4>
                        <p>Sourdough Base, Tomato Sauce, Mozzorella, Boyne Valley Cheese, Carmelised <br> onion, Pear,
                            Walnuts, Fresh Rocket & Parmigiano Reggiano <i>(G) (D) (N)</i></p>
                    </div>
                </div>
                <div class="menu-items">
                    <div class="menu-title">toasties</div>
                    <div class="single-menu">
                        <span>€12</span>
                        <img src="./assets/images/menu-images/margherita-for-mares.jpg" alt="image of toasted sandwich with chips">

                        <h4>Margherita for Mares</h4>
                        <p>Sourdough base, Tomato Sauce, Parmigiano Reggiano, Mozzorella, Fresh basil, Extra Virgin Olive Oil <i>(G) (D)</i></p>
                    </div>
                    <div class="single-menu">
                        <span>€10</span>
                        <img src="./assets/images/menu-images/garlic-pizza-bread-1.webp" alt="image of Pepperoni pizza">
                        <h4>Who's Taking The Horse to France?</h4>
                        <p>Sourdough base with Garlic Butter, Mozzorella and Rosemary <i>(G) (D)</i> </p>
                    </div>
                </div>
                <div class="menu-items">
                    <div class="menu-title">Extras</div>
                    <div class="single-menu">
                        <span>€13</span>
                        <img class="gourmet-chips" src="./assets/images/imgs-change-800px/no-animals-here.png"
                            alt="image of 2 bags of chips">
                        <h4>No Animals Here (Vegan)</h4>
                        <p>Sourdough base, Tomato Sauce, Vegan Mozzorella, Carmelised Onion, Green Olives, Vegan Pesto & Rocket <i>(G) (N) (S)</i></p>
                    </div>
                    <div class="single-menu">
                        <span>€1.50</span>
                        <img src="./assets/images/menu-images/sauces.jpg" alt="image of nachos">
                        <h4>Crust Dips</h4>
                        <p> Garlic Aioli (E), <br> Vegan Garlic Aioli (M), <br> Chilli <i>Honey</i> Dip</p>
                    </div>
                </div>
            </div>
        </div>
```
## Menu Images

![horse-to-france](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/685abc8c-5d8a-493e-a1e0-75153cd159bc)
![margherita-for-mares](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/2e18aa4b-4322-4be4-bda2-55736d03143d)
![no-animals-here-resized](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/84310069-b053-4bdc-9d1c-0dabb1e7fbc1)
![sauces](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/caa2fe46-6e10-4623-8129-562bddb17f85)


Menu Image Base
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/955f6cff-93da-4c51-b06f-1f7b80893293)

Menu text taken from [Instagram](https://www.instagram.com/p/C6Vva02MMaq/)
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/9baa9b12-d890-4dd6-a859-669d50edaca5)

Updated pizzas imgs & text
![image](https://github.com/JWalshe86/nags-with-notions4/assets/139468339/68fc1e1d-e1c2-4fc4-b3c8-ecafd7368c0f)



