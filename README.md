<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
	
<link href="Cc.css" rel="Stylesheet"/>

    <title>College Connect - Home</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
	<style>
	 
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :focus {
            outline: 2px solid #0056b3;
            outline-offset: 2px;
        }
        
        .skip-link {
            position: absolute;
            top: -40px;
            left: 6px;
            background: #0056b3;
            color: white;
            padding: 8px;
            text-decoration: none;
            z-index: 100;
            border-radius: 0 0 4px 4px;
            transition: top 0.3s;
        }
        
        .skip-link:focus {
            top: 0;
        }
        
        body {
            background-color: silver;
            line-height: 1.6;
            padding: 0 10px;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        header {
            background: #555; /* Improved contrast */
            color: white;
            padding: 15px;
        }
        
        .header-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
        }
        
        .logo-container {
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
        }
        
        .logo {
            width: 200px;
            height: 200px;
            border-radius: 100%;
            border: 1px solid white;
        }
      
        
        .search-bar {
            display: flex;
            flex-direction: column;
            width: 50%;
            max-width: 350px;
            margin: 30px;
        }
        
        .search-bar input {
            border: none;
            font-size: 16px;
            width: 100%;
            padding: 10px;
        }
        
        .search-bar button {
            padding: 12px 20px;
            background: #d40000; /* Improved contrast */
            color: white;
            border: none;
            cursor: pointer;
            font-weight: bold;
            width: 100%;
        }
        
        nav {
            background-color: #696969; /* Improved contrast */
            padding: 20px;
            border-radius: 20px;
            margin-bottom: 20px;
        }
        
        nav ul {
            list-style: none;
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        nav ul li {
            margin: 10px 0;
            width: 100%;
            text-align: center;
            transition: transform 0.3s ease;
        }
        
        nav ul li:hover {
            transform: translateY(-3px);
        }
        
        nav ul li a {
            color: #000080; /* navy */
            text-decoration: none;
            font-weight: bold;
            padding: 12px;
            display: block;
            border-radius: 8px;
            transition: all 0.3s ease;
        }
        
        nav ul li a:hover,
        nav ul li a:focus {
            background-color: rgba(255, 255, 255, 0.2);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        
        .login-container {
            display: flex;
            justify-content: center;
            margin-bottom: 20px;
        }
        
        .login-form {
            background-color: white;
            padding: 20px;
            border-radius: 10px;
            width: 100%;
        }
        
        .login-form h2 {
            font-size: 1.8rem;
            color: #000080; /* navy */
            background: #555; /* Improved contrast */
            padding: 12px;
            text-align: center;
        }
        
        .input-group {
            margin-bottom: 15px;
        }
        
        .input-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #000080; /* navy */
            font-size: 1rem;
        }
        
        .input-group input {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 16px;
        }
       
        .login-btn {
            width: 100%;
            padding: 12px;
            background: #696969; /* Improved contrast */
            color: #000080; /* navy */
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s ease;
            border: none;
        }
        
        .login-btn:hover,
        .login-btn:focus {
            background: #5a5a5a;
        }
        
        .signup-link {
            text-align: center;
            margin-top: 15px;
        }
        
        .signup-link a {
            color: #000080; /* navy */
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s ease;
        }
        
        .signup-link a:hover,
        .signup-link a:focus {
            color: #4a4a4a;
            text-decoration: underline;
        }

        .content {
            background-color: #696969; /* Improved contrast */
            padding: 20px;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        
        .content h2 {
            color: #000080; /* navy */
            margin-bottom: 15px;
            padding-bottom: 10px;
            font-size: 1.8rem;
        }
        
        .content p {
            margin-bottom: 15px;
            line-height: 2.0;
            color: white;
        }
        
        footer {
            text-align: center;
            padding: 20px;
            background-color: #696969; /* Improved contrast */
            color: #000080; /* navy */
            border-radius: 10px;
            margin-bottom: 20px;
        }
        
        .social-links {
            margin-top: 15px;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 10px;
        }
        
        .social-links a {
            display: inline-flex;
            align-items: center;
            color: white;
            text-decoration: none;
            padding: 10px 20px;
            border-radius: 50px;
            background: rgba(255, 255, 255, 0.1);
            width: 100%;
            max-width: 250px;
            justify-content: center;
            transition: all 0.3s ease;
        }
        
        .social-links a:hover,
        .social-links a:focus {
            background: rgba(255, 255, 255, 0.2);
            transform: translateY(-3px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        
        .social-links i {
            margin-right: 8px;
        }
        
        @media (min-width: 768px) {
            body {
                padding: 0 20px;
            }
            
            header {
                padding: 20px;
                margin-bottom: 30px;
            }
            
            .header-content {
                flex-direction: row;
                justify-content: space-between;
                text-align: left;
            }
            
            .logo-container {
                flex-direction: row;
                margin-bottom: 0;
            }
            
            .logo {
                margin-bottom: 0;
                margin-right: 15px;
            }
            
            .search-bar {
                flex-direction: row;
                width: auto;
                margin: 0;
            }
            
            .search-bar input {
                border-radius: 25px 0 0 25px;
                margin-bottom: 0;
                width: auto;
                min-width: 250px;
            }
            
            .search-bar button {
                border-radius: 0 25px 25px 0;
                width: auto;
                max-width: none;
                transition: background 0.3s ease;
            }
            
            .search-bar button:hover,
            .search-bar button:focus {
                background: #cc0000;
            }
            
            nav {
                padding: 15px;
                margin-bottom: 30px;
            }
            
            nav ul {
                flex-direction: row;
                justify-content: space-around;
            }
            
            nav ul li {
                margin: 0 10px;
                width: auto;
            }
            
            nav ul li a {
                display: inline;
                padding: 8px 15px;
            }
            
            .login-form {
                padding: 30px;
                max-width: 1200px;
            }
            
            .login-form h2 {
                font-size: 2.5rem;
                padding: 15px;
                margin-bottom: 25px;
            }
            
            .input-group {
                margin-bottom: 20px;
            }
            
            .input-group label {
                font-size: 1.1rem;
            }
            
            .input-group input {
                padding: 14px;
            }
            
            .login-btn {
                padding: 14px;
            }
            
            .signup-link {
                margin-top: 20px;
            }
            
            .content {
                padding: 30px;
                margin-bottom: 30px;
            }
            
            .content h2 {
                font-size: 2rem;
                margin-bottom: 20px;
            }
            
            .content p {
                margin-bottom: 20px;
            }
            
            footer {
                padding: 30px;
                margin-bottom: 30px;
            }
            
            .social-links {
                flex-direction: row;
                flex-wrap: wrap;
                justify-content: center;
                margin-top: 20px;
                gap: 15px;
            }
            
            .social-links a {
                width: auto;
                max-width: none;
            }
        }
        
        @media (min-width: 992px) {
            .header-content.with-logo {
                flex-direction: row;
                justify-content: space-between;
            }
        }
        
        /* High contrast mode support */
        @media (prefers-contrast: high) {
            body {
                background-color: #000;
                color: #fff;
            }
            
            header {
                background: #000;
                border: 2px solid #fff;
            }
            
            .content, nav, footer {
                background: #000;
                border: 2px solid #fff;
            }
            
            .login-form {
                background: #000;
                color: #fff;
                border: 2px solid #fff;
            }
            
            .input-group input {
                background: #000;
                color: #fff;
                border: 2px solid #fff;
            }
        }
        
        /* Reduced motion support */
        @media (prefers-reduced-motion: reduce) {
            * {
                transition: none !important;
                animation: none !important;
            }
            
            nav ul li:hover {
                transform: none;
            }
            
            .social-links a:hover,
            .social-links a:focus {
                transform: none;
            }
        }

	</style>
</head>
<body>
    <!-- Skip link for keyboard users -->
    <a href="#main-content" class="skip-link">Skip to main content</a>
    
    <header role="banner">
        <div class="header-content">
            <div class="header-content">
                <div class="logo-container">
                    <img src="https://abrda.ca/wp-content/uploads/2023/04/CADA-Illustrations-College_Connect.svg" 
                         class="logo" 
                         alt="College Connect Logo">
                </div>
                <div class="search-bar">
                    <label for="search-input" class="sr-only">Search</label>
                    <input type="text" id="search-input" placeholder="Search...">
                    <button aria-label="Search">Search</button>
                </div>
            </div>
        </div>
        
        <nav role="navigation" aria-label="Main navigation">
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="College Life.html">College life</a></li>
                <li><a href="#">Events</a></li>
                <li><a href="#">Clubs</a></li>
                <li><a href="#">Facilities</a></li>
            </ul>
        </nav>
    </header>
    
    <main id="main-content" role="main">
        <div class="login-container">
            <div class="login-form">
                <h2>Login to Your Account</h2>
                <form onsubmit="return false;">
                    <div class="input-group">
                        <label for="username">Username:</label>
                        <input type="text" id="username" placeholder="Enter your username" aria-required="true">
                    </div>
                    <div class="input-group">
                        <label for="password">Password:</label>
                        <input type="password" id="password" placeholder="Enter your password" aria-required="true">
                    </div>
                    <button type="button" class="login-btn" onclick="validateLogin()">Login</button>
                    <div class="signup-link">
                        <p>Don't have an account? <a href="#">Sign up now!</a></p>
                    </div>
                </form>
            </div>
        </div>
        
        <div class="content">
            <h2>Welcome to College Connect!</h2>
            <p>This platform is designed to keep every student connected in campus life in a simple and engaging way. Through College Connect, you can easily find the latest announcements, explore upcoming events, and stay informed about important deadlines. The website also provides quick access to student services, helpful resources, and opportunities to join clubs and activities that enrich your experience. Whether you are new to the college or already part of the community, College Connect is here to guide you and support your journey every step of the way.</p>
            
            <p>Discover campus life through housing, health services, entertainment, and student support that shape your daily experience. Stay updated with events including key dates, workshops, and cultural activities. Connect with peers by joining clubs to share interests and grow your skills. Make the most of campus facilities such as libraries, study areas, gyms, and cafeterias, all designed to support both your academic journey and personal well-being.</p>
        </div>
    </main>

    <footer role="contentinfo">
        <div>College Connect - Links - Social Media</div>
        <div class="social-links">
            <a href="https://wa.me/966506457917" title="Contact us on WhatsApp">
                <i class="fab fa-whatsapp" aria-hidden="true"></i> WhatsApp
            </a>
            <a href="https://mail.google.com/mail/u/0/#starred/FMfcgzQcpTPkrPGVxgjXXSRKMjWbhChV?compose=DmwnWsdKQCFQwnRFpZlNWGPHjznTwpLtlkKwtgZWRzdhWMVJnbQrcjVBPPwCvMdfLPQVbjTJwpqg" title="Email">
                <i class="fas fa-envelope" aria-hidden="true"></i> Email
            </a>
             <a href="https://forms.gle/9Ef9GA9SoJHjF8mM7" title="Complaints and Suggestions">
                <i class="fas fa-comment-dots" aria-hidden="true"></i> Complaints and Suggestions
            </a>
            <a href="https://x.com/itc_khobar?s=21" title="Twitter">
                <i class="fab fa-twitter" aria-hidden="true"></i> Twitter
            </a>
            <a href="https://www.instagram.com/itc_khobar?igsh=MXFqeTkwNnp1ZmE0eQ==" title="Instagram">
                <i class="fab fa-instagram" aria-hidden="true"></i> Instagram
            </a>
        </div>
    </footer>

    <script>
        function validateLogin() {
            var username = document.getElementById("username").value;
            var password = document.getElementById("password").value;
            if (username == "Maysan" && password == "2525") {
                alert("Welcome to College Connect!");
            } else {
                alert("Invalid username or password");
            }
        }
        
        const currentPage = window.location.pathname.split('/').pop();
const navLinks = document.querySelectorAll('nav a');

navLinks.forEach(link => {
    const linkPage = link.getAttribute('href');
    if (linkPage === currentPage || (currentPage === '' && linkPage === 'index.html')) {
        link.style.backgroundColor = 'rgba(255, 255, 255, 0.3)';
        link.style.boxShadow = '0 4px 8px rgba(0, 0, 0, 0.3)';
        link.setAttribute('aria-current', 'page');
    }
});
    </script>
</body>
</html>
