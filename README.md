# Ex.07 Restaurant Website
## Date:19.12.26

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
```
home.html
<html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <div class="luvi">
        <h1>Cadence</h1>
        <h3>Find your flavour rhythm </h3>
        <p class="quote">"Sit back,unwind,and dine at your own cadence"</p>
        <p class="intro">"Where great food sets the rhythm of your day"</p>
    <div class="pic">
        <img src="hotel1.png" alt="Restaurant interior">
        <img src="hotel 2.jpg" alt="courtyard">
        </div>

    </div>
    <footer>
        &copy;Meenu(26018345)
    </footer>
</body>
</html>

home.css
body 
{
    margin: 0;
    background-image: url("mad.jpeg");
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family: Arial;
    color: rgb(23, 3, 3);
}
header
{
    background-color:rgb(201, 174, 65);
    padding: 21px;
    width: 42%;
    position: fixed;
    top:0;
    right: 0;

    display: flex;
    justify-content: space-around;
}
header a
{
    color:rgb(244, 232, 232) ;
    font-family: "SCRIPT";
    text-decoration: none;
    font-size: 22px;
    font-weight: bold;
}
.luvi
{
    padding: 34px;
}
h1
{
    font-size: 69px;
    color: rgb(254, 255, 255);
    margin: 0;
    font-weight: bold;
}
h3
{
    font-size: 37px;
    margin-top: 0;
    margin-bottom: 23px;
    color: rgb(216, 248, 36);
}
.quote
{
    text-align: center;
    font-size: 25px;
    font-style: italic;
    margin-top: 20px;
    color: antiquewhite;
}
.intro
{
    text-align: center;
    font-size: 28px;
    margin: 34px;
    color: bisque;
}
.pic 
{
    display: flex;
    justify-content: center;
    gap: 100px;
}
.pic img 
{
    width: 55%;
    height: 290px;
    object-fit: cover;
}
footer
{
    background-color: #f79f9f;
    color: #050101;
    text-align: center;
   position: fixed;
    width: 100%;
    bottom: 0%;
}

menu.html
<html>
    <head>
        <title>Restaurant</title>
         <link rel="stylesheet" href="menu.css">
    </head>
     <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

    <h1>Menu</h1>
    <div class="diny">
        <div class="diny1"><img src="rice.png" alt="Rice"><h3>Indian Thali</h3><p>Rs. 500</p></div>
                <div class="diny1"><img src="briyani.png" alt="briyani"><h3>Chicken Briyani</h3><p>Rs. 180</p></div>
                <div class="diny1"><img src="pudding.png" alt="pud"><h3>Pudding</h3><p>Rs. 120</p></div>
                <div class="diny1"><img src="pancake.jpg" alt="pan"><h3>Choco Pancake</h3><p>Rs. 150</p></div>
                <div class="diny1"><img src="pizza.png" alt="pizza"><h3>Cheesey Pizza</h3><p>Rs. 100</p></div>
                <div class="diny1"><img src="salda.png" alt="sal"><h3>Pan Crispy Fish</h3><p>Rs. 250</p></div>
                <div class="diny1"><img src="pasta.png" alt="pasta"><h3>White Sauce Pasta</h3><p>Rs. 150</p></div>
                <div class="diny1"><img src="food.png" alt="food"><h3>Japanese Meal</h3><p>Rs. 700</p></div>
    </div>
    <footer>
        &copy;Meenu(26018345)
    </footer>
</body>
</html>

menu.css
body 
{
    margin: 0;
    background-image: url(mad.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color:rgb(201, 174, 65);
    padding: 21px;
    width: 42%;
    position: fixed;
    top:0;
    right: 0;

    display: flex;
    justify-content: space-around;
}



header a 

{
    color:rgb(244, 232, 232) ;
    font-family: "SCRIPT";
    text-decoration: none;
    font-size: 22px;
    font-weight: bold;
}

.diny
{
  display: flex;
  flex-direction: row;
  gap: 22px;
  justify-content: center;
  margin: 32px auto 0;
  max-width: 1320px;
}
h1
{
  color:rgb(250, 242, 242);
  font-size: 60px;
}

.diny1
{
  background: rgba(253, 231, 180, 0.96);
  color: #392f29;
  width: 220px;
  padding: 12px 12px 18px;
  border: 10px solid rgba(253, 192, 192, 0.75);
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 12px 28px rgba(238, 232, 232, 0.933);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.diny img
{
    
    width: 100%;
    height:150px;
}

footer 
{
    background-color: #f79f9f;
    color: #050101;
    text-align: center;
   position: fixed;
    width: 100%;
    bottom: 0%;
}

admin.html
<html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>
    <h1>Administration Team</h1>
     <div class="loop">
     
     <br><br>
        <div class="loop2"><img src="image 7.jpeg" alt="Madhu"><h3>Meenu </h3><p>CEO</p></div>
        <div class="loop2"><img src="images 1.jpg" alt="Vijay"><h3>Vijay</h3><p>Marketing Manager</p></div>
        <div class="loop2"><img src="image 2.jpeg" alt="Sam"><h3>Samantha</h3><p>Operations Manager</p></div>
        <div class="loop2"><img src="image 3.jpg" alt="pooja"><h3>Pooja Hegde</h3><p>HR Manager</p></div>
        <div class="loop2"><img src="image 4.jpg" alt="sara"><h3>Sara</h3><p>Executive Chef</p></div>
        <div class="loop2"><img src="image 6.jpg" alt="vishal"><h3>Sam vishal</h3><p>Customer Service Manager</p></div>
      </div>
    </div>
    <footer>
        &copy;Meenu(26018345)
    </footer>

    </body>
</html>

admin.css
body 
{
    margin: 0;
    background-image: url(mad.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

}

header
{
    background-color:rgb(201, 174, 65);
    padding: 21px;
    width: 42%;
    position: fixed;
    top:0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a 
{
    color:rgb(244, 232, 232) ;
    font-family: "SCRIPT";
    text-decoration: none;
    font-size: 22px;
    font-weight: bold;
}
h1
{
     padding: 30px 10px 14px;
  color:rgb(247, 234, 234);
  font-size: 80px;
}
.loop
{
  display: flex;
  flex-direction: row;
  gap: 20px;
  justify-content: center;
  margin: 35px auto 0;
  max-width: 1320px;
}

.loop2
{
  background:rgb(241, 201, 149);
  color:rgb(144, 80, 80);
  width: 220px;
  padding: 12px 12px 18px;
  border: 10px solid rgba(166, 134, 134, 0.75);
  border-radius: 25px;
  text-align: center;
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.32);
  transition: transform 180ms ease, box-shadow 180ms ease;
}

.loop img
{
    
    width: 100%;
    height:140px;
}

footer 
{
    background-color: #f79f9f;
    color: #050101;
    text-align: center;
   position: fixed;
    width: 100%;
    bottom: 0%;
}

contact.html
<html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
    <header>
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </header>

        <div class="maddy">
        <br>
        <h1>CONTACT</h1>
        <h2>Visit us at:</h2>
        <p>Cadence<br>123 Tea Nagar<br>Chennai<br>India</p>
        <h2>Phone:</h2>
        <p>+91 1092837456</p>
        <h2>Email ID:</h2>
        <p>cadence@gmail.com</p>
        </div>

    <footer>
        &copy;Meenu(26018345)
    </footer>
    </body>
</html>

contact.css
body
{
    margin: 0;
    background-image: url(mad.jpeg);
    background-size: cover;
    background-position: center;
    background-attachment: fixed;

    font-family: Arial;
    color: whitesmoke;
}

header
{
    background-color:rgb(201, 174, 65);
    padding: 21px;
    width: 42%;
    position: fixed;
    top:0;
    right: 0;

    display: flex;
    justify-content: space-around;
}


header a
{
    color:rgb(244, 232, 232) ;
    font-family: "SCRIPT";
    text-decoration: none;
    font-size: 22px;
    font-weight: bold;
}

.maddy
{
  text-align: center;
  margin: auto;
  padding: 25x 34x;
  border-radius:15x;
}
h1 
{
  text-align: left;          
  color:rgb(250, 245, 238);
  font-size: 75px;
}
h2
{
    text-align: center;
    color: goldenrod;
    font-size: 25px;
}
  
p
{
  text-align: center;
  font-size: 25px;
  line-height: 1.50;
  color: antiquewhite;
}
footer
{
    background-color: #f79f9f;
    color: #050101;
    text-align: center;
    position: fixed;
    width: 100%;
    bottom: 0%;
}
```

## OUTPUT:
<img width="1043" height="505" alt="Screenshot 2026-12-24 145921" src="https://github.com/user-attachments/assets/ba0f777a-d1de-44e0-a370-00e564f9d7f0" />
<img width="1030" height="487" alt="Screenshot 2026-12-24 145939" src="https://github.com/user-attachments/assets/cae07e70-d509-4895-a890-21e9500f2de3" />
<img width="1821" height="864" alt="image" src="https://github.com/user-attachments/assets/f5c24c2c-c4e7-4c9a-bc99-435e12d6b05f" />
<img width="1040" height="481" alt="Screenshot 2026-12-24 150003" src="https://github.com/user-attachments/assets/a33d87f1-c9ef-4c26-9cab-8bf8f8e525cc" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
