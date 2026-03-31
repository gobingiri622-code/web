<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mechanic Mitra | Your Trusted Auto Service Partner</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
       
        :root {
            --primary: #1a5f7a;
            --secondary: #57C5B6;
            --accent: #FF8C32;
            --dark: #0A2647;
            --light: #f8f9fa;
            --gray: #6c757d;
            --danger: #dc3545;
            --success: #28a745;
        }
       
        body {
            background-color: #f5f5f5;
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
        }
       
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
       
        /* Header Styles */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            padding: 15px 0;
            transition: all 0.3s ease;
            background-color: rgba(26, 95, 122, 0.95);
        }
       
        header.scrolled {
            background-color: var(--primary);
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);
            padding: 10px 0;
        }
       
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
       
        .logo {
            display: flex;
            align-items: center;
            text-decoration: none;
        }
       
        .logo-icon {
            width: 50px;
            height: 50px;
            background-color: var(--accent);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 10px;
            color: white;
            font-size: 24px;
        }
       
        .logo-text {
            color: white;
        }
       
        .logo-text h1 {
            font-size: 24px;
            font-weight: 700;
            line-height: 1.2;
        }
       
        .logo-text p {
            font-size: 12px;
            opacity: 0.8;
        }
       
        .nav-links {
            display: flex;
            list-style: none;
        }
       
        .nav-links li {
            margin-left: 25px;
        }
       
        .nav-links a {
            text-decoration: none;
            color: white;
            font-weight: 600;
            font-size: 16px;
            transition: color 0.3s;
            padding: 5px 0;
            position: relative;
        }
       
        .nav-links a:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            background: var(--accent);
            left: 0;
            bottom: -5px;
            transition: width 0.3s;
        }
       
        .nav-links a:hover:after,
        .nav-links a.active:after {
            width: 100%;
        }
       
        .nav-links a:hover {
            color: var(--accent);
        }
       
        .header-cta {
            display: flex;
            align-items: center;
            gap: 15px;
        }
       
        .phone-number {
            display: flex;
            align-items: center;
            color: white;
            font-weight: 600;
            font-size: 16px;
        }
       
        .phone-number i {
            margin-right: 8px;
            color: var(--accent);
        }
       
        .cta-button {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 10px 24px;
            border-radius: 4px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }
       
        .cta-button:hover {
            background-color: #e67a22;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(255, 140, 50, 0.2);
        }
       
        /* Hero Section */
        .hero {
            padding: 180px 0 100px;
            background: linear-gradient(rgba(10, 38, 71, 0.85), rgba(26, 95, 122, 0.9)),
                        url('https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            position: relative;
        }
       
        .hero-content {
            max-width: 700px;
        }
       
        .hero h1 {
            font-size: 3.2rem;
            margin-bottom: 20px;
            line-height: 1.2;
        }
       
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            opacity: 0.9;
        }
       
        .hero-buttons {
            display: flex;
            gap: 15px;
            margin-top: 30px;
        }
       
        .secondary-button {
            background-color: transparent;
            color: white;
            border: 2px solid white;
            padding: 10px 24px;
            border-radius: 4px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
        }
       
        .secondary-button:hover {
            background-color: rgba(255, 255, 255, 0.1);
        }
       
        /* Services Section */
        .services {
            padding: 100px 0;
            background-color: white;
        }
       
        .section-title {
            text-align: center;
            margin-bottom: 60px;
        }
       
        .section-title h2 {
            font-size: 2.5rem;
            color: var(--dark);
            margin-bottom: 15px;
            position: relative;
            display: inline-block;
        }
       
        .section-title h2:after {
            content: '';
            position: absolute;
            width: 70px;
            height: 4px;
            background-color: var(--accent);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }
       
        .section-title p {
            color: var(--gray);
            max-width: 700px;
            margin: 20px auto 0;
        }
       
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
            margin-top: 30px;
        }
       
        .service-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            border-top: 4px solid var(--primary);
        }
       
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.12);
            border-top-color: var(--accent);
        }
       
        .service-icon {
            height: 80px;
            background-color: rgba(26, 95, 122, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 36px;
        }
       
        .service-content {
            padding: 25px;
        }
       
        .service-content h3 {
            color: var(--dark);
            margin-bottom: 15px;
        }
       
        /* Booking Section */
        .booking {
            padding: 100px 0;
            background-color: #f8f9fa;
        }
       
        .booking-container {
            display: flex;
            flex-wrap: wrap;
            gap: 50px;
            align-items: center;
        }
       
        .booking-form {
            flex: 1;
            min-width: 300px;
            background-color: white;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
        }
       
        .booking-form h3 {
            color: var(--dark);
            margin-bottom: 25px;
            font-size: 1.8rem;
        }
       
        .form-group {
            margin-bottom: 20px;
        }
       
        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--dark);
            font-weight: 600;
        }
       
        .form-control {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 16px;
            transition: border 0.3s;
        }
       
        .form-control:focus {
            outline: none;
            border-color: var(--primary);
        }
       
        .booking-info {
            flex: 1;
            min-width: 300px;
        }
       
        .booking-info h3 {
            color: var(--dark);
            margin-bottom: 20px;
            font-size: 1.8rem;
        }
       
        .info-list {
            list-style: none;
            margin-top: 30px;
        }
       
        .info-list li {
            display: flex;
            align-items: flex-start;
            margin-bottom: 25px;
        }
       
        .info-list i {
            color: var(--accent);
            font-size: 24px;
            margin-right: 15px;
            margin-top: 5px;
        }
       
        /* Mechanics Section */
        .mechanics {
            padding: 100px 0;
            background-color: white;
        }
       
        .mechanics-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }
       
        .mechanic-card {
            background-color: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            transition: transform 0.3s ease;
            text-align: center;
        }
       
        .mechanic-card:hover {
            transform: translateY(-10px);
        }
       
        .mechanic-img {
            height: 200px;
            background-color: #e9ecef;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 80px;
        }
       
        .mechanic-info {
            padding: 25px;
        }
       
        .mechanic-info h4 {
            color: var(--dark);
            margin-bottom: 5px;
        }
       
        .mechanic-info p {
            color: var(--accent);
            font-weight: 600;
            margin-bottom: 15px;
        }
       
        .mechanic-rating {
            color: #FFC107;
            margin-bottom: 15px;
        }
       
        /* Testimonials */
        .testimonials {
            padding: 100px 0;
            background-color: #f8f9fa;
        }
       
        .testimonial-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 50px;
        }
       
        .testimonial-card {
            background-color: white;
            border-radius: 8px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
            position: relative;
        }
       
        .testimonial-card:before {
            content: '"';
            position: absolute;
            top: 20px;
            left: 20px;
            font-size: 60px;
            color: rgba(26, 95, 122, 0.1);
            font-family: serif;
            line-height: 1;
        }
       
        .testimonial-text {
            margin-bottom: 20px;
            font-style: italic;
            color: var(--gray);
        }
       
        .testimonial-author {
            display: flex;
            align-items: center;
        }
       
        .author-avatar {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background-color: #e9ecef;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-right: 15px;
            color: var(--primary);
            font-weight: bold;
        }
       
        .author-info h5 {
            color: var(--dark);
            margin-bottom: 5px;
        }
       
        .author-info p {
            color: var(--gray);
            font-size: 14px;
        }
       
        /* CTA Section */
        .cta-section {
            padding: 100px 0;
            background: linear-gradient(rgba(26, 95, 122, 0.9), rgba(10, 38, 71, 0.9)),
                        url('https://images.unsplash.com/photo-1533473359331-0135ef1b58bf?ixlib=rb-4.0.3&auto=format&fit=crop&w=1600&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
        }
       
        .cta-section h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }
       
        .cta-section p {
            font-size: 1.2rem;
            max-width: 700px;
            margin: 0 auto 40px;
            opacity: 0.9;
        }
       
        /* Footer */
        footer {
            background-color: var(--dark);
            color: #cbd5e1;
            padding: 70px 0 30px;
        }
       
        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 50px;
        }
       
        .footer-column h3 {
            color: white;
            margin-bottom: 25px;
            font-size: 1.3rem;
            position: relative;
            padding-bottom: 10px;
        }
       
        .footer-column h3:after {
            content: '';
            position: absolute;
            width: 50px;
            height: 3px;
            background-color: var(--accent);
            bottom: 0;
            left: 0;
        }
       
        .footer-links {
            list-style: none;
        }
       
        .footer-links li {
            margin-bottom: 12px;
        }
       
        .footer-links a {
            color: #94a3b8;
            text-decoration: none;
            transition: color 0.3s;
        }
       
        .footer-links a:hover {
            color: var(--accent);
        }
       
        .contact-info {
            list-style: none;
        }
       
        .contact-info li {
            display: flex;
            align-items: flex-start;
            margin-bottom: 15px;
        }
       
        .contact-info i {
            color: var(--accent);
            margin-right: 10px;
            margin-top: 5px;
        }
       
        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }
       
        .social-icons a {
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: all 0.3s;
        }
       
        .social-icons a:hover {
            background-color: var(--accent);
            transform: translateY(-3px);
        }
       
        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: #94a3b8;
        }
       
        /* Responsive Styles */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 2.5rem;
            }
           
            .nav-links {
                display: none;
            }
           
            .mobile-menu-btn {
                display: block;
                background: none;
                border: none;
                font-size: 24px;
                color: white;
                cursor: pointer;
            }
           
            .header-cta {
                display: none;
            }
        }
       
        @media (min-width: 993px) {
            .mobile-menu-btn {
                display: none;
            }
        }
       
        @media (max-width: 768px) {
            .hero-buttons {
                flex-direction: column;
                align-items: flex-start;
            }
           
            .booking-container {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header id="header">
        <div class="container header-container">
            <a href="#" class="logo">
                <div class="logo-icon">
                    <i class="fas fa-tools"></i>
                </div>
                <div class="logo-text">
                    <h1>Mechanic Mitra</h1>
                    <p>Your Trusted Auto Service Partner</p>
                </div>
            </a>
           
            <button class="mobile-menu-btn">
                <i class="fas fa-bars"></i>
            </button>
           
            <ul class="nav-links">
                <li><a href="#home" class="active">Home</a></li>
                <li><a href="#services">Services</a></li>
                <li><a href="#booking">Booking</a></li>
                <li><a href="#mechanics">Mechanics</a></li>
                <li><a href="#testimonials">Testimonials</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
           
            <div class="header-cta">
                <div class="phone-number">
                    <i class="fas fa-phone-alt"></i>
                    <span>+9779867108577</span>
                </div>
                <a href="#booking" class="cta-button">Book Now</a>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h1>Professional Auto Repair & Maintenance Services</h1>
                <p>At Mechanic Mitra, we provide reliable, high-quality car repair and maintenance services with certified mechanics and state-of-the-art equipment. Your vehicle's health is our priority.</p>
               
                <div class="hero-buttons">
                    <a href="#booking" class="cta-button">Book Service Now</a>
                    <a href="#services" class="secondary-button">Our Services</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <div class="section-title">
                <h2>Our Services</h2>
                <p>We offer a comprehensive range of automotive services to keep your vehicle running smoothly and safely.</p>
            </div>
           
            <div class="services-grid">
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-oil-can"></i>
                    </div>
                    <div class="service-content">
                        <h3>Oil Change & Lubrication</h3>
                        <p>Regular oil changes to keep your engine running smoothly and extend its lifespan.</p>
                        <a href="#" class="cta-button" style="padding: 8px 20px; margin-top: 15px; display: inline-block;">Learn More</a>
                    </div>
                </div>
               
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tire"></i>
                    </div>
                    <div class="service-content">
                        <h3>Tire Services</h3>
                        <p>Tire rotation, balancing, alignment, and replacement services for optimal performance.</p>
                        <a href="#" class="cta-button" style="padding: 8px 20px; margin-top: 15px; display: inline-block;">Learn More</a>
                    </div>
                </div>
               
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-car-battery"></i>
                    </div>
                    <div class="service-content">
                        <h3>Battery Services</h3>
                        <p>Battery testing, replacement, and electrical system diagnostics.</p>
                        <a href="#" class="cta-button" style="padding: 8px 20px; margin-top: 15px; display: inline-block;">Learn More</a>
                    </div>
                </div>
               
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tachometer-alt"></i>
                    </div>
                    <div class="service-content">
                        <h3>Brake Repair</h3>
                        <p>Complete brake inspection, pad replacement, and rotor servicing.</p>
                        <a href="#" class="cta-button" style="padding: 8px 20px; margin-top: 15px; display: inline-block;">Learn More</a>
                    </div>
                </div>
               
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-temperature-low"></i>
                    </div>
                    <div class="service-content">
                        <h3>AC Repair</h3>
                        <p>AC system diagnostics, refrigerant recharge, and component repair.</p>
                        <a href="#" class="cta-button" style="padding: 8px 20px; margin-top: 15px; display: inline-block;">Learn More</a>
                    </div>
                </div>
               
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-cogs"></i>
                    </div>
                    <div class="service-content">
                        <h3>Engine Diagnostics</h3>
                        <p>Advanced computer diagnostics to identify and fix engine problems.</p>
                        <a href="#" class="cta-button" style="padding: 8px 20px; margin-top: 15px; display: inline-block;">Learn More</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Section -->
    <section class="booking" id="booking">
        <div class="container">
            <div class="section-title">
                <h2>Book a Service</h2>
                <p>Schedule an appointment for your vehicle service. Our team will contact you to confirm details.</p>
            </div>
           
            <div class="booking-container">
                <div class="booking-form">
                    <h3>Service Request Form</h3>
                    <form id="bookingForm">
                        <div class="form-group">
                            <label for="name">Full Name</label>
                            <input type="text" id="name" class="form-control" placeholder="Enter your name" required>
                        </div>
                       
                        <div class="form-group">
                            <label for="phone">Phone Number</label>
                            <input type="tel" id="phone" class="form-control" placeholder="Enter your phone number" required>
                        </div>
                       
                        <div class="form-group">
                            <label for="email">Email Address</label>
                            <input type="email" id="email" class="form-control" placeholder="Enter your email" required>
                        </div>
                       
                        <div class="form-group">
                            <label for="vehicle">Vehicle Type</label>
                            <select id="vehicle" class="form-control" required>
                                <option value="">Select vehicle type</option>
                                <option value="hatchback">Hatchback</option>
                                <option value="sedan">Sedan</option>
                                <option value="suv">SUV</option>
                                <option value="muv">MUV</option>
                                <option value="luxury">Luxury Car</option>
                                <option value="two-wheeler">Two Wheeler</option>
                            </select>
                        </div>
                       
                        <div class="form-group">
                            <label for="service">Service Required</label>
                            <select id="service" class="form-control" required>
                                <option value="">Select service</option>
                                <option value="On site repairings">Oil Change</option>
                                <option value="brake-service">Brake Service</option>
                                <option value="tire-service">Tire Service</option>
                                <option value="ac-repair">AC Repair</option>
                                <option value="battery">Battery Service</option>
                                <option value="general-checkup">General Checkup</option>
                                <option value="other">Other</option>
                            </select>
                        </div>
                       
                        <div class="form-group">
                            <label for="date">Preferred Date</label>
                            <input type="date" id="date" class="form-control" required>
                        </div>
                       
                        <button type="submit" class="cta-button" style="width: 100%; padding: 12px;">Book Appointment</button>
                    </form>
                </div>
               
                <div class="booking-info">
                    <h3>Why Choose Mechanic Mitra?</h3>
                    <p>We provide transparent pricing, certified mechanics, genuine spare parts, and a satisfaction guarantee on all our services.</p>
                   
                    <ul class="info-list">
                        <li>
                            <i class="fas fa-certificate"></i>
                            <div>
                                <h4>Certified Mechanics</h4>
                                <p>Our team consists of certified and experienced professionals.</p>
                            </div>
                        </li>
                        <li>
                            <i class="fas fa-shield-alt"></i>
                            <div>
                                <h4>Warranty on Services</h4>
                                <p>All services come with a comprehensive warranty for your peace of mind.</p>
                            </div>
                        </li>
                        <li>
                            <i class="fas fa-clock"></i>
                            <div>
                                <h4>On-Time Service</h4>
                                <p>We value your time and ensure services are completed as promised.</p>
                            </div>
                        </li>
                        <li>
                            <i class="fas fa-rupee-sign"></i>
                            <div>
                                <h4>Transparent Pricing</h4>
                                <p>No hidden charges. We provide detailed estimates before starting work.</p>
                            </div>
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Mechanics Section -->
    <section class="mechanics" id="mechanics">
        <div class="container">
            <div class="section-title">
                <h2>Our Certified Mechanics</h2>
                <p>Meet our team of skilled and certified mechanics with years of experience in auto repair.</p>
            </div>
           
            <div class="mechanics-grid">
                <div class="mechanic-card">
                    <div class="mechanic-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="mechanic-info">
                        <h4>Rajesh Kumar</h4>
                        <p>Senior Mechanic</p>
                        <div class="mechanic-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                        <p>15+ years experience in engine repair and diagnostics.</p>
                    </div>
                </div>
               
                <div class="mechanic-card">
                    <div class="mechanic-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="mechanic-info">
                        <h4>Vikram Singh</h4>
                        <p>Brake Specialist</p>
                        <div class="mechanic-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <p>Expert in brake systems and suspension repair.</p>
                    </div>
                </div>
               
                <div class="mechanic-card">
                    <div class="mechanic-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="mechanic-info">
                        <h4>Anil Sharma</h4>
                        <p>AC Specialist</p>
                        <div class="mechanic-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                        </div>
                        <p>10+ years specializing in automotive AC systems.</p>
                    </div>
                </div>
               
                <div class="mechanic-card">
                    <div class="mechanic-img">
                        <i class="fas fa-user"></i>
                    </div>
                    <div class="mechanic-info">
                        <h4>Sanjay Patel</h4>
                        <p>Electrical Expert</p>
                        <div class="mechanic-rating">
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star"></i>
                            <i class="fas fa-star-half-alt"></i>
                        </div>
                        <p>Specializes in electrical systems and battery services.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="testimonials" id="testimonials">
        <div class="container">
            <div class="section-title">
                <h2>Customer Testimonials</h2>
                <p>See what our customers have to say about their experience with Mechanic Mitra.</p>
            </div>
           
            <div class="testimonial-grid">
                <div class="testimonial-card">
                    <div class="testimonial-text">
                        "Excellent service! My car's AC wasn't working properly, and the team at Mechanic Mitra diagnosed and fixed the issue quickly. Transparent pricing and professional service."
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">AK</div>
                        <div class="author-info">
                            <h5>Laxman Kc</h5>
                            <p>Maruti Suzuki Owner</p>
                        </div>
                    </div>
                </div>
               
                <div class="testimonial-card">
                    <div class="testimonial-text">
                        "I've been taking my Honda City to Mechanic Mitra for 3 years now. They always provide honest advice and never push unnecessary repairs. Highly recommended!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">PS</div>
                        <div class="author-info">
                            <h5>Tej Thapa</h5>
                            <p>Honda City Owner</p>
                        </div>
                    </div>
                </div>
               
                <div class="testimonial-card">
                    <div class="testimonial-text">
                        "My car broke down unexpectedly, and Mechanic Mitra provided emergency service. They towed my vehicle, repaired it quickly, and at a reasonable price. Great service!"
                    </div>
                    <div class="testimonial-author">
                        <div class="author-avatar">RG</div>
                        <div class="author-info">
                            <h5>Evana Giri</h5>
                            <p>Hyundai Creta Owner</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta-section">
        <div class="container">
            <h2>Need Emergency Car Repair?</h2>
            <p>Our emergency repair service is available 24/7. Call us anytime for immediate assistance.</p>
            <a href="tel:+9779867108577" class="cta-button" style="font-size: 18px; padding: 15px 30px;">
                <i class="fas fa-phone-alt"></i> Call Now: +9779867108577
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Mechanic Mitra</h3>
                    <p>Your trusted partner for all automotive repair and maintenance needs. We provide reliable, high-quality services with certified mechanics.</p>
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
               
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#home">Home</a></li>
                        <li><a href="#services">Services</a></li>
                        <li><a href="#booking">Booking</a></li>
                        <li><a href="#mechanics">Mechanics</a></li>
                        <li><a href="#testimonials">Testimonials</a></li>
                    </ul>
                </div>
               
                <div class="footer-column">
                    <h3>Our Services</h3>
                    <ul class="footer-links">
                        <li><a href="#">Oil Change</a></li>
                        <li><a href="#">Brake Repair</a></li>
                        <li><a href="#">Tire Services</a></li>
                        <li><a href="#">AC Repair</a></li>
                        <li><a href="#">Battery Services</a></li>
                        <li><a href="#">Engine Diagnostics</a></li>
                    </ul>
                </div>
               
                <div class="footer-column">
                    <h3>Contact Us</h3>
                    <ul class="contact-info">
                        <li>
                            <i class="fas fa-map-marker-alt"></i>
                            <div>Bharatpur-12, Basantachowk, Chitwan,Nepal </div>
                        </li>
                        <li>
                            <i class="fas fa-phone-alt"></i>
                            <div>+9779867108577 <br> </div>
                        </li>
                     
