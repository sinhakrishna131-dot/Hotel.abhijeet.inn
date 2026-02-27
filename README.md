# Hotel.abhijeet.inn [blackbox-output-code-8S8AXYX6GQ.html](https://github.com/user-attachments/files/25607034/blackbox-output-code-8S8AXYX6GQ.html)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Abhijeet Inn | Hotel & Stay</title>
    <style>
        /* --- CSS STYLES --- */
        :root {
            --primary-color: #1a252f;
            --accent-color: #e74c3c;
            --secondary-color: #3498db;
            --light-bg: #f9f9f9;
            --text-color: #2c3e50;
            --gold: #f1c40f;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: var(--light-bg);
            color: var(--text-color);
            overflow-x: hidden;
        }

        /* --- ANIMATIONS --- */
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(60px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        @keyframes zoomIn {
            from { opacity: 0; transform: scale(0.9); }
            to { opacity: 1; transform: scale(1); }
        }

        .animate-slide-up { animation: slideUp 1s ease forwards; }
        .animate-zoom { animation: zoomIn 1s ease forwards; }

        /* Staggered delays */
        .delay-1 { animation-delay: 0.2s; opacity: 0; }
        .delay-2 { animation-delay: 0.4s; opacity: 0; }
        .delay-3 { animation-delay: 0.6s; opacity: 0; }

        /* Navigation */
        nav {
            background: rgba(26, 37, 47, 0.95);
            color: white;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 15px rgba(0,0,0,0.2);
            backdrop-filter: blur(10px);
        }

        nav .logo {
            font-size: 1.8rem;
            font-weight: 700;
            letter-spacing: 1px;
        }

        nav .logo span { color: var(--gold); }

        nav ul {
            list-style: none;
            display: flex;
        }

        nav ul li { margin-left: 30px; }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: 0.3s;
            position: relative;
        }

        nav ul li a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            background: var(--gold);
            bottom: -5px;
            left: 0;
            transition: 0.3s;
        }

        nav ul li a:hover::after { width: 100%; }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1566073771259-6a8506099945?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: white;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 3px;
            animation: slideUp 1s ease;
        }

        .hero p {
            font-size: 1.5rem;
            margin-bottom: 30px;
            animation: slideUp 1s ease 0.2s backwards;
        }

        .btn {
            padding: 15px 40px;
            background: var(--accent-color);
            color: white;
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
            text-transform: uppercase;
            font-weight: bold;
            text-decoration: none;
            border-radius: 50px;
            transition: all 0.3s ease;
            box-shadow: 0 5px 15px rgba(231, 76, 60, 0.4);
            animation: slideUp 1s ease 0.4s backwards;
        }

        .btn:hover {
            background: #c0392b;
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(231, 76, 60, 0.6);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: auto;
            padding: 5rem 1rem;
        }

        /* Section Titles */
        .section-title {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 10px;
            position: relative;
            display: inline-block;
        }

        .section-title h2::after {
            content: '';
            width: 70px;
            height: 4px;
            background: var(--accent-color);
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 2px;
        }

        /* Rooms Section */
        .rooms-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 3rem;
        }

        .room-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            transition: all 0.4s ease;
            position: relative;
        }

        .room-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 25px 50px rgba(0,0,0,0.2);
        }

        .room-img {
            height: 220px;
            width: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .room-card:hover .room-img {
            transform: scale(1.1);
        }

        .img-container {
            overflow: hidden;
        }

        .room-info {
            padding: 1.5rem;
            text-align: center;
        }

        .room-name {
            color: var(--primary-color);
            font-size: 1.5rem;
            margin-bottom: 5px;
            font-weight: 700;
        }

        .price {
            color: var(--accent-color);
            font-weight: 800;
            font-size: 2rem;
            margin-bottom: 20px;
            display: block;
        }

        .features {
            list-style: none;
            margin-bottom: 20px;
            border-top: 1px solid #eee;
            padding-top: 15px;
            text-align: left;
            display: inline-block;
        }

        .features li {
            margin-bottom: 8px;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
        }

        .features li i {
            color: #27ae60;
            margin-right: 10px;
            font-size: 1rem;
        }

        .room-btn {
            width: 100%;
            padding: 12px;
            background: var(--primary-color);
            color: white;
            border: none;
            font-weight: bold;
            cursor: pointer;
            border-radius: 8px;
            transition: 0.3s;
            font-size: 1rem;
        }

        .room-btn:hover {
            background: var(--accent-color);
        }

        /* Booking Section */
        .booking-section {
            background: linear-gradient(135deg, var(--primary-color) 0%, #2c3e50 100%);
            padding: 5rem 1rem;
        }

        .booking-section .section-title h2 {
            color: white;
        }

        .booking-section .section-title h2::after {
            background: var(--gold);
        }

        .booking-form {
            max-width: 600px;
            margin: auto;
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.3);
        }

        .form-title {
            text-align: center;
            font-size: 1.8rem;
            color: var(--primary-color);
            margin-bottom: 2rem;
            font-weight: 700;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--primary-color);
            font-size: 0.95rem;
        }

        .form-group input, 
        .form-group select {
            width: 100%;
            padding: 14px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1rem;
            transition: 0.3s;
            background: #f9f9f9;
        }

        .form-group input:focus, 
        .form-group select:focus {
            border-color: var(--secondary-color);
            outline: none;
            background: white;
        }

        .submit-btn {
            width: 100%;
            padding: 16px;
            background: var(--accent-color);
            color: white;
            border: none;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 10px;
            cursor: pointer;
            transition: 0.3s;
            margin-top: 1rem;
        }

        .submit-btn:hover {
            background: #c0392b;
        }

        /* Footer */
        footer {
            background: #0f151a;
            color: #bdc3c7;
            text-align: center;
            padding: 2rem;
        }

        footer p { margin-bottom: 5px; }
        footer .logo { color: white; margin-bottom: 10px; display: block; font-size: 1.5rem;}

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.2rem; }
            .hero p { font-size: 1.1rem; }
            nav { flex-direction: column; padding: 1rem; }
            nav ul { margin-top: 15px; }
            nav ul li { margin: 0 10px; }
            .booking-form { padding: 1.5rem; }
        }
    </style>
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="logo">Abhijeet <span>Inn</span></div>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#rooms">Rooms</a></li>
            <li><a href="#booking">Book A Stay Hotel</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <h1>Welcome to Abhijeet Inn</h1>
        <p>Comfortable Stay at Affordable Prices</p>
        <a href="#booking" class="btn">Book Now</a>
    </section>

    <!-- Rooms Section -->
    <section id="rooms" class="container">
        <div class="section-title animate-slide-up">
            <h2>Our Rooms</h2>
        </div>

        <div class="rooms-grid">
            
            <!-- 1. Standard Room -->
            <div class="room-card animate-slide-up delay-1">
                <div class="img-container">
                    <img src="https://images.unsplash.com/photo-1631049307264-da0ec9d70304?ixlib=rb-1.1.0&auto=format&fit=crop&w=600&q=80" alt="Standard Room" class="room-img">
                </div>
                <div class="room-info">
                    <h3 class="room-name">Standard Room</h3>
                    <span class="price">₹1400</span>
                    <ul class="features">
                        <li><i class="fas fa-check-circle"></i> Air Conditioning (AC)</li>
                        <li><i class="fas fa-check-circle"></i> LED TV</li>
                        <li><i class="fas fa-check-circle"></i> Food Service 24/7</li>
                        <li><i class="fas fa-check-circle"></i> Free Wi-Fi</li>
                        <li><i class="fas fa-check-circle"></i> Comfortable Bed</li>
                    </ul>
                    <button class="room-btn" onclick="selectRoom('Standard Room')">Book Now</button>
                </div>
            </div>

            <!-- 2. Deluxe Room -->
            <div class="room-card animate-slide-up delay-2">
                <div class="img-container">
                    <img src="https://images.unsplash.com/photo-1611892440504-42a792e24d32?ixlib=rb-1.1.0&auto=format&fit=crop&w=600&q=80" alt="Deluxe Room" class="room-img">
                </div>
                <div class="room-info">
                    <h3 class="room-name">Deluxe Room</h3>
                    <span class="price">₹1700</span>
                    <ul class="features">
                        <li><i class="fas fa-check-circle"></i> Air Conditioning (AC)</li>
                        <li><i class="fas fa-check-circle"></i> LED TV</li>
                        <li><i class="fas fa-check-circle"></i> Food Service 24/7</li>
                        <li><i class="fas fa-check-circle"></i> Free Wi-Fi</li>
                        <li><i class="fas fa-check-circle"></i> Comfortable Bed</li>
                    </ul>
                    <button class="room-btn" onclick="selectRoom('Deluxe Room')">Book Now</button>
                </div>
            </div>

            <!-- 3. Luxury Room -->
            <div class="room-card animate-slide-up delay-3">
                <div class="img-container">
                    <img src="https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?ixlib=rb-1.1.0&auto=format&fit=crop&w=600&q=80" alt="Luxury Room" class="room-img">
                </div>
                <div class="room-info">
                    <h3 class="room-name">Luxury Room</h3>
                    <span class="price">₹2100</span>
                    <ul class="features">
                        <li><i class="fas fa-check-circle"></i> Air Conditioning (AC)</li>
                        <li><i class="fas fa-check-circle"></i> LED TV</li>
                        <li><i class="fas fa-check-circle"></i> Food Service 24/7</li>
                        <li><i class="fas fa-check-circle"></i> Free Wi-Fi</li>
                        <li><i class="fas fa-check-circle"></i> Comfortable Bed</li>
                    </ul>
                    <button class="room-btn" onclick="selectRoom('Luxury Room')">Book Now</button>
                </div>
            </div>

        </div>
    </section>

    <!-- Booking Section -->
    <section id="booking" class="booking-section">
        <div class="section-title animate-slide-up">
            <h2>Book A Stay Hotel</h2>
        </div>
        
        <div class="booking-form animate-zoom">
            <h3 class="form-title">Booking Form</h3>
            
            <form onsubmit="submitBooking(event)">
                <div class="form-group">
                    <label for="name">Full Name</label>
                    <input type="text" id="name" required placeholder="Enter your name">
                </div>
                
                <div class="form-group">
                    <label for="phone">Phone Number</label>
                    <input type="tel" id="phone" required placeholder="Enter your phone number">
                </div>
                
                <div class="form-group">
                    <label for="checkin">Check-In Date</label>
                    <input type="date" id="checkin" required>
                </div>
                
                <div class="form-group">
                    <label for="room-type">Select Room Category</label>
                    <select id="room-type">
                        <option value="Standard Room">Standard Room - ₹1400</option>
                        <option value="Deluxe Room">Deluxe Room - ₹1700</option>
                        <option value="Luxury Room">Luxury Room - ₹2100</option>
                    </select>
                </div>
                
                <button type="submit" class="submit-btn">Submit Booking</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="logo">Abhijeet <span>Inn</span></div>
        <p>Hotel & Stay</p>
        <p>Contact: +91 98765 43210</p>
    </footer>

    <!--
