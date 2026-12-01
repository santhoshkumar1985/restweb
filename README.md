# Ex.05 Complex Problem: Restaurant Website
## Date:1/12/2026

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
<html>
    <head>
        <title>my foodpage</title>
        <link rel="stylesheet" href="dora.css">
    </head>
        <body>
            <h1>MENU</h1>
            <div class="f" >
                <a href="tyson.html">HOME</a>
                <a href="dora.html">MENU</a>
                <a href="kai.html">ADMIN</a>
                <a href="lik.html">CONTACT</a>
            </div>
            <div class="parent">
                <div class="child">
                    <img src="pizza.jpg">
                    <h2>pizza</h2>
                    <h3>₹150</h3>                    
                </div>
                <div class="child">
                    <img src="panner.jpg">
                    <h2>paneer masala</h2>
                    <h3>₹90</h3>                    
                </div>
                <div class="child">
                    <img src="IDLI and vada.jpg">
                    <h2>methu vada</h2>
                    <h3>₹200</h3>                    
                </div>
                <div class="child">
                    <img src="pasta.jpg">
                    <h2>pasta</h2>
                    <h3>₹50</h3>                    
                </div>
                <div class="child">
                    <img src="burger.jpg">
                    <h2>burger</h2>
                    <h3>₹200</h3>                    
                </div>
                <div class="child">
                    <img src="leg.jpg">
                    <h2>chicken leg</h2>
                    <h3>₹120</h3>
                </div>
                <div class="child">
                    <img src="puri.jpg">
                    <h2>puri</h2>
                    <h3>₹35</h3>
                </div> 
            
            </div>
            <footer>
                Santhosh kumar k(26019408)&copy;
            </footer>  
        </body>
</html>
.f
{
    display: flex;
    position: fixed;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 30%;
    background-color:aqua ;
    height: 25px;
    top: 0;
    right: 0;
    margin-left: 36%;
    margin-right: 36%;
    border-style:double;
}
a
{
    text-decoration: none;
    color: black;
}
body
{
    background-image: url(e.png);
    background-size: 100%;
}
h1
{
    background-color:yellow;
    text-align: center;
    justify-content: space-around;
    width: 30%;
    margin-right: 30%;
    margin-left: 36%;
    margin-top: 34;

}
footer
{
    display: flex;
    flex-direction: row;
    background-color:yellowgreen;
    left: 0;
    bottom: 0;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    
    font-size: larger;
}

.parent
{
    display: flex;
    justify-content: space-around;
    gap: 5px;
    margin-top: 140px;
    align-items: center;
}
.child
{
    background-color:aquamarine;
    border: 5px solid gold;
    width: 130px;
    height: 320px;
    text-align: center;
    padding: 15px;
}
.child img
{
    width: 100%;
    height: 200;
    border-radius: 80%;
}
body
{
    background-image: url(bg.jpg);
    background-size:100%;
}
.f
{
    display: flex;
    position: fixed;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 30%;
    background-color:aqua ;
    height: 25px;
    top: 0;
    right: 0;
    margin-left: 36%;
    margin-right: 36%;
    border-style:double;
}
a
{
    text-decoration: none;
    color: black;
}
h1
{
    
    background-color: plum;
    border: 5px solid black;
    width: 50%;
    font-size: 70px;
    margin-top: 5%;
    margin-left: 30%;
    font-weight: 10%;
    text-align: center;
    
}
.mother
{
    display: flex;
    justify-content: space-around;
    gap: 8px;
    margin-top: 120px;
    align-items: center;
}
.child
{
    background-color: aqua;
    width: 160px;
    height: 310px;
    text-align: center;
    padding: 20px;
    object-fit: cover;
}
.child img
{
    width: 100%;
    height: 200;
    border: 5px solid black;
    
    border-radius: 20px
}
footer
{
    display: flex;
    flex-direction: row;
    background-color:bisque;
    left: 0;
    bottom: 0;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    font-size: larger;
}
body
{
    background-image: url(lll.jpg);
    background-size: 100%;
}
<html>
    <head>
        <title>my foodpage</title>
        <link rel="stylesheet" href="kai.css">
    </head>
    <body>
        <h1>Team</h1>
        <div class="f" >
                <a href="tyson.html">HOME</a>
                <a href="dora.html">MENU</a>
                <a href="kai.html">ADMIN</a>
                <a href="lik.html">CONTACT</a>
            </div>
        <div class="mother">
            <div class="child">
                <img src="sth.jpeg">
                <b><p>Santhosh kumar k</p></b>
                <P>CEO</P>
            </div>
            <div class="child">
                <img src="kai.jpg">
                <h2>kai</h2>
                <P>Head manager</P>
            </div>
            <div class="child">
                <img src="cm.jpg">
                <h2>CM</h2>
                <P>Marketing manager</P>
            </div>
            <div class="child">
                <img src="MSD.jpg">
                <h2>MSD</h2>
                <P>Operation manager</P>
            </div>
            <div class="child">
                <img src="drasil.jpg">
                <h2>free</h2>
                <P>HR Manager</P>
            </div>
            <div class="child">
                <img src="ray.jpg">
                <h2>ray</h2>
                <P>Executive chef</P>
            </div>
            <div class="child">
                <img src="roman.jpg">
                <h2>roman</h2>
                <P>Customer service manager</P>
            </div>
        </div>
        <footer>
                Santhosh kumar k (26019408)&copy;
        </footer>
    </body>
</html>
.f
{
    display: flex;
    position: fixed;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 30%;
    background-color:aqua ;
    height: 25px;
    top: 0;
    right: 0;
    margin-left: 36%;
    margin-right: 36%;
    border-style:double;
}
a
{
    text-decoration: none;
    color: black;
}
h1
{
    margin-top: 40px;
    font-size: 50px;
    background-color: yellow;
    width: 20%;
    border-radius: 20px;
    text-align: center;
    margin-top: 5%;
    margin-left: 30%;    
}
.l
{
    display: flex;
    flex-direction: row;
    gap: 30px;
    font-size: 25px;
}
.o
{
    background-color: yellow;
    display: flex;
    flex-direction: row;
    gap: 20px;
    margin-left: 5%;
    margin-top: 10%;
    border-radius: 20px;
}
footer
{
    display: flex;
    flex-direction: row;
    background-color:chartreuse;
    color:black;
    left: 0;
    bottom: 0;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    
    font-size: larger;
}
body
{
    background-image: url(restt.png);
    background-size: 100%;
}
<html>
    <head>
        <title>my foodpage</title>
        <link rel="stylesheet" href="lik.css.css">
    </head>
        <body>
            
            <div class="f" >
                <a href="tyson.html">HOME</a>
                <a href="dora.html">MENU</a>
                <a href="kai.html">ADMIN</a>
                <a href="lik.html">CONTACT</a>
            </div>
           
            <h1>CONTACT</h1>
            <div class="l">
                <div class="o">
                <h2>ADDRESS</h2>
                <div class="p">
                    <p>3/3 nandhipenda,</p>
                    <p>velakalnatham,</p>
                    <p>natrampalli(tk),</p>
                    <p>thirupathur(dt).</p>
                </div>
                </div>
                <div class="o">
                <h3>PHONE NO</h3>
                <p>
                    9176393443
                </p>
                </div>
                <div class="o">
                <h4>EMAIL ID</h4>
                <p>
                    sandy151985@gmail.com
                </p>                
            <footer>
                Santhosh kumar k(26019408)
            </footer>
        </body>
</html>
.f
{
    display: flex;
    position: fixed;
    font-size: larger;
    flex-direction: row;
    justify-content: space-around;
    width: 30%;
    background-color:aqua ;
    height: 25px;
    top: 0;
    right: 0;
    margin-left: 36%;
    margin-right: 36%;
    border-style:double;
}
a
{
    text-decoration: none;
    color: black;
}
body
{
    background-image: url(ret.jpg);
    background-size: 100%;
}

.image
{
    display: flex;
    flex-direction: row;

}
.santhosh
{
    display: flex;
    justify-content: center;
    gap: 200px;
    width: 100%; 
}
.santhosh img
{
    border-radius: 20px;
    border: 5px solid rosybrown;
}
h1
{
    margin-top: 10%;
    text-align: center;
    color: yellow;
    font-family:Georgia, 'Times New Roman', Times, serif;
    font-weight: 200;
    font-size: 500%;
    width: 100%;
}
footer
{
    display: flex;
    flex-direction: row;
    background-color:chartreuse;
    color:black;
    left: 0;
    bottom: 0;
    position: fixed;
    width: 100%;
    justify-content: space-around;
    
    font-size: larger;
}
html>
    <head>
        <title>santhi page</title>
        <link rel="stylesheet" href="tyson.css">
    </head>
        <body>
            <h1 ></h1>
            <div class="f" >
                <a href="tyson.html">HOME</a>
                <a href="dora.html">MENU</a>
                <a href="kai.html">ADMIN</a>
                <a href="lik.html">CONTACT</a>
            </div>
            
            <div class="santhosh">
                <img src="rest im.jpg" width="25%">
                <img src="rest img.jpg" width="25%">
            </div> 
            <footer>
                Santhosh Kumar K (26019408)&copy;
            </footer>    
        </body>
</html>
```

## OUTPUT:
![alt text](<Screenshot (78)-2.png>)
![alt text](<Screenshot (79)-1.png>)
![alt text](<Screenshot (80).png>)
![alt text](<Screenshot (81).png>)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
