# Ex.05 Complex Problem: Restaurant Website
## Date:30/11/26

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
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
<head>
  <title>Home - Saffron Table</title>
  <link rel="stylesheet" href="home.css">
</head>
<body>
  <div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>Saffron Table</h1>
  <h2>The taste of spice and tradition!</h2>
  <p class="quote">"Where every meal feels like a warm welcome."</p>
  <p class="intro">A cozy bistro serving fresh, flavourful dishes made from traditional recipes and the finest spices.</p>

  <div class="gallery">
    <img src="restaurant1.jpeg" alt="Restaurant inside">
    <img src="restaurant2.jpeg" alt="Restaurant courtyard">
  </div>

  <div class="footer">&copy; Lakshitha M - (26018363)</div>
</body>
</html>
home.css
body {
  
  background-image: url("background.jpeg");
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  color: white;
  margin: 0;
  padding: 20px;
}

.navbar {
  background-color: wheat;
  border: 2px solid black;
  width: 600px;
  float: right;
  text-align: center;
  padding: 15px;
}

.navbar a {
  color: purple;
  margin: 0 20px;
  font-size: 18px;
}

h1 {
  color:brown ;
  font-size: 60px;
  clear: both;
  padding-top: 40px;
}

h2 {
  color:chocolate;
  font-weight: normal;
  text-align: center;
}

.quote {
  color:cornflowerblue;
  text-align: center;
  font-style: italic;
  font-size: 22px;
  text-align: center;
}

.intro {
  color:crimson;
  text-align: center;
  font-size: 20px;
}

.gallery {
  text-align: center;
  margin-top: 30px;
}

.gallery img {
  width: 400px;
  height: 250px;
  margin: 10px;
}

.footer {
  position: fixed;
  bottom: 0%;
  background-color: gray;
  color: black;
  text-align: center;
  padding: 5px;
  margin-top: 30px;
  width: 100%;
  left:0%;
}
menu.html
<html>
<head>
  <title>Menu - Saffron Table</title>
  <link rel="stylesheet" href="menu.css">
</head>
<body>
  <div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>MENU</h1>

  <div class="card">
    <img src="burger.jpeg" alt="Chicken Burger">
    <h3>Chicken Burger</h3>
    <p>Rs. 215</p>
  </div>
  <div class="card">
    <img src="tacos.jpeg" alt="Tacos">
    <h3>Tacos</h3>
    <p>Rs. 190</p>
  </div>
  <div class="card">
    <img src="pizzarolls.jpeg" alt="Pizza Rools">
    <h3>Pizza Rools</h3>
    <p>Rs. 150</p>
  </div>
  <div class="card">
    <img src="tandoori.jpeg" alt="Tandoori">
    <h3>Tandoori</h3>
    <p>Rs. 290</p>
  </div>
  <div class="card">
    <img src="popcorn.jpeg" alt="Popcorn Chicken">
    <h3>Popcorn Chicken</h3>
    <p>Rs. 170</p>
  </div>
  <div class="card">
    <img src="paneer.jpeg" alt="Paneer Manchurian">
    <h3>Paneer Manchurian</h3>
    <p>Rs. 200</p>
  </div>
  
  <div class="card">
    <img src="oreo.jpeg" alt="Oreo Milkshake">
    <h3>Oreo Milkshake</h3>
    <p>Rs. 175</p>
  </div>
  <div class="card">
    <img src="choco.jpeg" alt="ChocoLava">
    <h3>ChocoLava</h3>
    <p>Rs. 200</p>
  </div>
  
  
  <div class="footer">&copy; Lakshitha M - (26018363)</div>
</body>
</html>
menu.css
body {
  
  background-image: url("background1.png");
  background-size: cover;
  margin: 0;
  padding: 20px;
}

.navbar {
  background-color:wheat;
  border: 2px solid black;
  width: 600px;
  float: right;
  text-align: center;
  padding: 15px;
}

.navbar a {
  color:deeppink;
  margin: 0 20px;
  font-size: 18px;
}

h1 {
  color:indianred;
  font-size: 60px;
  clear: both;
  padding-top: 40px;
}

.card {
  background-color: purple;
  color: white;
  width: 180px;
  display: inline-block;
  text-align: center;
  padding: 15px;
  margin: 10px;
  border-radius: 10px;
  vertical-align: top;
}

.card img {
  width: 140px;
  height: 140px;
  object-fit: cover;
}

.card p {
  color:hotpink;
  font-weight: bold;
  font-size: 18px;
}

.footer {
  background-color:coral;
  color: white;
  text-align: center;
  position: fixed;
  width: 100%;
  padding: 5px;
  margin-top: 30px;
  clear: both;
  left:0%;
}
admin.html
<html>
<head>
  <title>Admin - Saffron Table</title>
  <link rel="stylesheet" href="admin.css">
</head>
<body>
  <div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>ADMINISTRATION TEAM</h1>

  <div class="member">
    <img src="lakshitha.png" alt="Lakshitha M">
    <h3>Lakshitha M</h3>
    <p>CEO</p>
  </div>
  <div class="member">
    <img src="saipallavi.png" alt="saipallavi">
    <h3>SaiPallavi</h3>
    <p>Marketing Manager</p>
  </div>
  <div class="member">
    <img src="shinchan.png" alt="shinchan">
    <h3>Shinchan</h3>
    <p>Operations Manager</p>
  </div>
  <div class="member">
    <img src="Samantha.png" alt="samantha">
    <h3>Samantha</h3>
    <p>HR Manager</p>
  </div>
  <div class="member">
    <img src="vijay.png" alt="Vijay ">
    <h3>Vijay </h3>
    <p>Executive Chef</p>
  </div>
  <div class="member">
    <img src="pathirana.png" alt="Pathirana">
    <h3>Pathirana</h3>
    <p>Customer Service Manager</p>
  </div>

  <div class="footer">&copy; Lakshitha M - (26018363)</div>
</body>
</html>
admin.css
body {
 
  background-image:  url("background2.png");
  background-size: cover;
  margin: 0;
  padding: 20px;
}

.navbar {
  background-color:aliceblue;
  border: 2px solid black;
  width: 600px;
  float: right;
  text-align: center;
  padding: 15px;
}

.navbar a {
  color: purple;
  margin: 0 20px;
  font-size: 18px;
}

h1 {
  color:whitesmoke;
  font-size: 60px;
  clear: both;
  padding-top: 40px;
}

.member {
  background-color:coral;
  width: 200px;
  display: inline-block;
  text-align: center;
  padding: 15px;
  margin: 10px;
  border-radius: 10px;
  vertical-align: top;
}

.member img {
  width: 170px;
  height: 200px;
  border-radius: 50%;
  object-fit: cover;
}

.member h3 {
  margin-top: 15px;
}

.footer {
  position: fixed;
  bottom: 0%;
  background-color: gray;
  text-align: center;
  padding: 5px;
  margin-top: 30px;
  clear: both;
  width: 100%;
  left: 0%;
}
contact.html
<html>
<head>
  <title>Contact - Saffron Table</title>
  <link rel="stylesheet" href="contact.css">
</head>
<body>
  <div class="navbar">
    <a href="home.html">HOME</a>
    <a href="menu.html">MENU</a>
    <a href="admin.html">ADMIN</a>
    <a href="contact.html">CONTACT</a>
  </div>

  <h1>CONTACT</h1>

  <h2>Contact Person:</h2>
  <p>Lakshitha M</p>

  <h2>Visit us at:</h2>
  <p>Saffron Table</p>
  <p>18 Rosewood Avenue, Koramangala,</p>
  <p>Bengaluru 560034, Karnataka</p>
  <p>India</p>

  <h2>Phone:</h2>
  <p>+91 978851xxxx</p>

  <h2>Email ID:</h2>
  <p>Xxxx@gmail.com</p>

  <div class="footer">&copy; Lakshitha M - (26018363)</div>
</body>
</html>
contact.css
body {
  
  background-image: url("background3.png");
  background-size: cover;
  color: white;
  margin: 0;
  padding: 20px;
}

.navbar {
  background-color:whitesmoke;
  border: 2px solid black;
  width: 600px;
  float: right;
  text-align: center;
  padding: 15px;
}

.navbar a {
  color: purple;
  margin: 0 20px;
  font-size: 18px;
}

h1 {
  color:deeppink;
  font-size: 60px;
  clear: both;
  padding-top: 40px;
}

h2 {
  margin-bottom: 5px;
}

p {
  margin-top: 0;
  font-size: 20px;
}

.footer {
  position: fixed;
  bottom:0%;
  background-color:wheat;
  color: black;
  text-align: center;
  padding: 5px;
  margin-top: 30px;
  width: 100%;
  left:0%;
}
```
## OUTPUT:
![alt text](<Screenshot (49).png>)
![alt text](<Screenshot (50).png>)

![alt text](<Screenshot (52).png>)
![alt text](<Screenshot (53).png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
