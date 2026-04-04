<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Walter Kenyan Farm</title>
    <style>
        /* Basic Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            color: #333;
            line-height: 1.6;
        }

        header {
            background-color: #28a745;
            color: white;
            padding: 20px 0;
            text-align: center;
        }

        header h1 {
            font-size: 2.5em;
        }

        nav {
            background-color: #333;
            overflow: hidden;
        }

        nav ul {
            list-style: none;
            padding: 0;
            margin: 0;
            display: flex;
            justify-content: center;
        }

        nav ul li {
            margin: 0 20px;
        }

        nav ul li a {
            color: white;
            text-decoration: none;
            padding: 14px 20px;
            display: block;
            font-size: 1.1em;
        }

        nav ul li a:hover {
            background-color: #575757;
        }

        .main-content {
            padding: 40px 20px;
            text-align: center;
        }

        .main-content h2 {
            margin-bottom: 20px;
            color: #28a745;
        }

        .farm-description {
            font-size: 1.2em;
            line-height: 1.8;
            margin-bottom: 40px;
        }

        .gallery {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            margin-top: 20px;
        }

        .gallery img {
            width: 250px;
            height: 250px;
            object-fit: cover;
            border-radius: 10px;
            margin-bottom: 20px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }

        @media (max-width: 768px) {
            nav ul {
                flex-direction: column;
            }

            .gallery {
                flex-direction: column;
            }
        }

    </style>
</head>
<body>

    <!-- Header Section -->
    <header>
        <h1>Welcome to Walter Kenyan Farm</h1>
        <p>Your source for the freshest farm produce and beautiful animals</p>
    </header>

    <!-- Navigation -->
    <nav>
        <ul>
            <li><a href="#about">About Us</a></li>
            <li><a href="#gallery">Gallery</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Main Content Section -->
    <div class="main-content">

        <!-- About Section -->
        <section id="about">
            <h2>About Walter Kenyan Farm</h2>
            <p class="farm-description">
                Welcome to Walter Kenyan Farm, a family-owned farm nestled in the heart of Kenya. We specialize in growing organic produce and raising happy, healthy animals. Our mission is to provide the local community with fresh and sustainable farm products. From fresh vegetables to free-range poultry, we take pride in everything we do.
            </p>
        </section>

        <!-- Animal Gallery Section -->
        <section id="gallery">
            <h2>Our Farm Animals</h2>
            <div class="gallery">
                <img src="https://via.placeholder.com/250x250?text=Cow" alt="Cow">
                <img src="https://via.placeholder.com/250x250?text=Chicken" alt="Chicken">
                <img src="https://via.placeholder.com/250x250?text=Goat" alt="Goat">
                <img src="https://via.placeholder.com/250x250?text=Sheep" alt="Sheep">
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact">
            <h2>Contact Us</h2>
            <p>If you have any questions or would like to purchase our farm products, feel free to reach out to us!</p>
            <p>Email: <a href="mailto:info@walterkenyanfarm.com">info@walterkenyanfarm.com</a></p>
            <p>Phone: +254 700 123 456</p>
        </section>

    </div>

    <!-- Footer Section -->
    <footer>
        <p>&copy; 2026 Walter Kenyan Farm. All rights reserved.</p>
    </footer>

</body>
</html>
