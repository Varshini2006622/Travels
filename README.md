
<html>
<head>
    <title>Travel & Tourism</title>

    <style>
        body {
            margin: 0;
            font-family: Arial;
            background-color: #f2f8ff;
        }

        header {
            background-color: #0077b6;
            color: white;
            text-align: center;
            padding: 20px;
        }

        nav {
            background-color: #023e8a;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 20px;
        }

        .container {
            display: flex;
            justify-content: center;
            gap: 20px;
            padding: 30px;
            flex-wrap: wrap;
        }

        .box {
            background-color: white;
            width: 250px;
            border: 2px solid #0077b6;
            border-radius: 10px;
            text-align: center;
            padding: 15px;
        }

        .box img {
            width: 100%;
            height: 150px;
            border-radius: 8px;
        }

        button {
            background-color: #0077b6;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
        }

        footer {
            background-color: #023e8a;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

<header>
    <h1>TRAVEL WORLD</h1>
    <p>Explore The Beautiful World</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Places</a>
    <a href="#">Packages</a>
    <a href="#">Contact</a>
</nav>

<h2 style="text-align:center;">
    Popular Tourist Places
</h2>

<div class="container">

    <div class="box">
        <img src="https://images.unsplash.com/photo-1524492412937-b28074a5d7da?w=500">
        <h2>Taj Mahal</h2>
        <p>Agra, India</p>
        <p>Price: ₹5000</p>
        <button>Book Now</button>
    </div>

    <div class="box">
        <img src="https://images.unsplash.com/photo-1477587458883-47145ed94245?w=500">
        <h2>Jaipur</h2>
        <p>Rajasthan, India</p>
        <p>Price: ₹6000</p>
        <button>Book Now</button>
    </div>

    <div class="box">
        <img src="https://images.unsplash.com/photo-1602216056096-3b40cc0c9944?w=500">
        <h2>Kerala</h2>
        <p>God's Own Country</p>
        <p>Price: ₹7000</p>
        <button>Book Now</button>
    </div>

</div>

<footer>
    <p>© 2026 Travel World | All Rights Reserved</p>
    <p>Contact: travelworld@gmail.com</p>
</footer>

</body>
</html>
