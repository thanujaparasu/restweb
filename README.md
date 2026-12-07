# Ex.07 Restaurant Website
## Date:7-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:


# EXPERIMENT 5 – RESTAURANT WEBSITE
## SPICE & SOUL – A Taste Worth Remembering

### PROGRAM:

### 1. index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice & Soul | Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>SPICE <span>& SOUL</span></h1>
    <p>A Taste Worth Remembering</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section class="hero">
    <div>
        <p class="tag">AUTHENTIC INDIAN CUISINE</p>
        <h2>Where Every Bite<br>Tells a Story.</h2>
        <p>Discover the magic of authentic flavours and unforgettable dining.</p>
        <a class="btn" href="menu.html">Explore Our Menu</a>
    </div>
</section>

<footer>
    <p>© 2026 Spice & Soul | Crafted with Passion</p>
</footer>

</body>
</html>
```

### 2. menu.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menu | Spice & Soul</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>SPICE <span>& SOUL</span></h1>
    <p>A Taste Worth Remembering</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section>
    <h2>Our Special Menu</h2>
    <p class="subtitle">Discover our delicious dishes</p>

    <div class="cards">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=600" alt="Paneer curry">
            <h3>Paneer Butter Masala</h3>
            <p>Rich and creamy Indian curry</p>
            <b>₹240</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=600" alt="Biryani">
            <h3>Chicken Biryani</h3>
            <p>Traditional aromatic biryani</p>
            <b>₹280</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=600" alt="Butter chicken">
            <h3>Butter Chicken</h3>
            <p>Our signature creamy delight</p>
            <b>₹290</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1567188040759-fb8a883dc6d8?w=600" alt="Paneer tikka">
            <h3>Paneer Tikka</h3>
            <p>Smoky grilled cottage cheese</p>
            <b>₹220</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=600" alt="Indian thali">
            <h3>South Indian Thali</h3>
            <p>A traditional feast of flavours</p>
            <b>₹250</b>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1563805042-7684c019e1cb?w=600" alt="Ice cream">
            <h3>Chocolate Ice Cream</h3>
            <p>Rich and creamy dessert</p>
            <b>₹100</b>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 Spice & Soul | Crafted with Passion</p>
</footer>

</body>
</html>
```

### 3. administration.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Administration | Spice & Soul</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>SPICE <span>& SOUL</span></h1>
    <p>A Taste Worth Remembering</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section class="about">
    <h2>Meet Our Administration</h2>
    <p class="subtitle">The passionate people behind our success</p>

    <div class="team">
        <div>
            <h3>Arun Kumar</h3>
            <p>General Manager</p>
        </div>

        <div>
            <h3>Priya Sharma</h3>
            <p>Operations Manager</p>
        </div>

        <div>
            <h3>Rahul Dev</h3>
            <p>Head Chef</p>
        </div>

        <div>
            <h3>Ananya Rao</h3>
            <p>HR Manager</p>
        </div>

        <div>
            <h3>Vikram Singh</h3>
            <p>Finance Manager</p>
        </div>

        <div>
            <h3>Meera Nair</h3>
            <p>Customer Relations Manager</p>
        </div>
    </div>
</section>

<footer>
    <p>© 2026 Spice & Soul | Crafted with Passion</p>
</footer>

</body>
</html>
```

### 4. contact.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us | Spice & Soul</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>SPICE <span>& SOUL</span></h1>
    <p>A Taste Worth Remembering</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section id="contact">
    <h2>Get In Touch</h2>
    <p>We would love to welcome you!</p>

    <div class="team">
        <div>
            <h3>Our Address</h3>
            <p>12, Grand Spice Avenue</p>
            <p>Anna Nagar, Chennai</p>
        </div>

        <div>
            <h3>Phone</h3>
            <p>+91 98765 43210</p>
        </div>

        <div>
            <h3>Email</h3>
            <p>hello@spiceandsoul.example</p>
        </div>

        <div>
            <h3>Opening Hours</h3>
            <p>Monday – Sunday</p>
            <p>11:00 AM – 10:30 PM</p>
        </div>
    </div>
</section>

<footer>
    <p>© 2026 Spice & Soul | Crafted with Passion</p>
</footer>

</body>
</html>
```

### 5. style.css
```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #171717;
    color: #fff;
    font-family: Arial, sans-serif;
}

header {
    text-align: center;
    padding: 28px;
}

header h1 {
    color: #e9b75a;
    font-size: 38px;
    letter-spacing: 4px;
}

header span {
    color: white;
}

header p {
    color: #bbb;
    margin-top: 8px;
}

nav {
    background: #292929;
    padding: 18px;
    text-align: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 0 25px;
    font-weight: bold;
}

nav a:hover {
    color: #e9b75a;
}

.hero {
    min-height: 420px;
    display: flex;
    align-items: center;
    padding: 60px 10%;
    background: linear-gradient(90deg, #000d, #0004),
    url("https://images.unsplash.com/photo-1547592180-85f173990554?w=1600") center/cover;
}

.hero h2 {
    font-size: 48px;
    color: #f4c66c;
    margin: 15px 0;
}

.hero p {
    margin-bottom: 22px;
}

.tag {
    letter-spacing: 3px;
    color: #e9b75a;
}

.btn {
    display: inline-block;
    background: #d99d3d;
    color: #171717;
    padding: 13px 22px;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 55px 8%;
    text-align: center;
}

section h2 {
    color: #e9b75a;
    font-size: 32px;
    margin-bottom: 15px;
}

.subtitle {
    color: #bbb;
    margin-bottom: 30px;
}

.cards {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.card {
    background: #292929;
    width: 280px;
    padding: 15px;
    border-radius: 10px;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 7px;
}

.card h3 {
    margin: 15px 0 8px;
}

.card p {
    color: #bbb;
    margin-bottom: 10px;
}

.card b {
    color: #e9b75a;
}

.about {
    background: #222;
}

.team {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
    margin-top: 30px;
}

.team div {
    background: #333;
    padding: 25px;
    border-radius: 8px;
    min-width: 190px;
}

.team p {
    color: #bbb;
    margin-top: 8px;
}

#contact p {
    margin: 12px;
}

footer {
    background: #292929;
    text-align: center;
    padding: 20px;
    color: #bbb;
}

@media(max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 8px;
    }

    .hero h2 {
        font-size: 34px;
    }
}
```



## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (334)" src="https://github.com/user-attachments/assets/31b6d7f7-a2a4-4d9a-a931-7944aa4a572d" />

<img width="1920" height="1080" alt="Screenshot (335)" src="https://github.com/user-attachments/assets/ce6e555e-5dc9-4b3c-8cd9-7f808b8b1148" />
<img width="1920" height="1080" alt="Screenshot (336)" src="https://github.com/user-attachments/assets/e9b17c37-a2bb-4737-a7cf-9995a03e6c93" />
<img width="1920" height="1080" alt="Screenshot (337)" src="https://github.com/user-attachments/assets/f1223e4f-13a4-45a4-a030-086d2e354a1b" />





## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
