# website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Prasanth International School</title>

    <!-- GOOGLE FONT -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <style>

        /* =========================
           ROOT COLORS
        ========================== */

        :root{
            --primary:#14532d;
            --secondary:#22c55e;
            --accent:#facc15;
            --light:#f8fafc;
            --dark:#0f172a;
        }

        /* =========================
           RESET
        ========================== */

        *{
            margin:0;
            padding:0;
            box-sizing:border-box;
        }

        html{
            scroll-behavior:smooth;
        }

        body{
            font-family:'Poppins',sans-serif;
            background:#f1f5f9;
            color:#333;
            line-height:1.6;
        }

        img{
            width:100%;
            display:block;
        }

        section{
            padding:5rem 2rem;
        }

        .container{
            max-width:1200px;
            margin:auto;
        }

        /* =========================
           HEADER
        ========================== */

        header{
            background:rgba(20,83,45,0.95);
            position:sticky;
            top:0;
            z-index:1000;
            backdrop-filter:blur(10px);
        }

        .navbar{
            display:flex;
            justify-content:space-between;
            align-items:center;
            max-width:1200px;
            margin:auto;
            padding:1rem 2rem;
        }

        .logo{
            color:white;
            font-size:1.7rem;
            font-weight:700;
        }

        nav ul{
            display:flex;
            list-style:none;
            gap:2rem;
        }

        nav a{
            text-decoration:none;
            color:white;
            transition:0.3s;
            font-weight:500;
        }

        nav a:hover{
            color:var(--accent);
        }

        .menu-btn{
            display:none;
            color:white;
            font-size:1.8rem;
            cursor:pointer;
        }

        /* =========================
           HERO SECTION
        ========================== */

        .hero{
            min-height:90vh;
            background:
            linear-gradient(rgba(0,0,0,0.5),rgba(0,0,0,0.5)),
            url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?q=80&w=1400&auto=format&fit=crop')
            center/cover;
            display:flex;
            justify-content:center;
            align-items:center;
            text-align:center;
            color:white;
            padding:2rem;
        }

        .hero-content{
            max-width:800px;
            animation:fadeIn 1s ease;
        }

        .hero h1{
            font-size:3.5rem;
            margin-bottom:1rem;
        }

        .hero p{
            font-size:1.2rem;
            margin-bottom:2rem;
        }

        .hero-btn{
            padding:1rem 2rem;
            background:var(--accent);
            border:none;
            border-radius:8px;
            font-size:1rem;
            font-weight:600;
            cursor:pointer;
            transition:0.3s;
        }

        .hero-btn:hover{
            transform:translateY(-5px);
            background:#eab308;
        }

        /* =========================
           SECTION TITLE
        ========================== */

        .section-title{
            text-align:center;
            margin-bottom:3rem;
        }

        .section-title h2{
            font-size:2.5rem;
            color:var(--primary);
        }

        .section-title p{
            color:#64748b;
        }

        /* =========================
           ABOUT
        ========================== */

        .about-grid{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
            gap:3rem;
            align-items:center;
        }

        .about-image img{
            border-radius:15px;
            box-shadow:0 10px 25px rgba(0,0,0,0.2);
        }

        .about-text h3{
            font-size:2rem;
            color:var(--primary);
            margin-bottom:1rem;
        }

        .about-text p{
            margin-bottom:1rem;
        }

        /* =========================
           STATS
        ========================== */

        .stats{
            background:var(--primary);
            color:white;
        }

        .stats-grid{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
            gap:2rem;
            text-align:center;
        }

        .stat-box h2{
            color:var(--accent);
            font-size:3rem;
        }

        /* =========================
           COURSES
        ========================== */

        .courses-grid{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
            gap:2rem;
        }

        .course-card{
            background:white;
            border-radius:15px;
            overflow:hidden;
            box-shadow:0 5px 20px rgba(0,0,0,0.1);
            transition:0.4s;
        }

        .course-card:hover{
            transform:translateY(-10px);
        }

        .course-content{
            padding:1.5rem;
        }

        .course-content h3{
            margin-bottom:1rem;
            color:var(--primary);
        }

        /* =========================
           GALLERY
        ========================== */

        .gallery-grid{
            display:grid;
            grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
            gap:1rem;
        }

        .gallery-grid img{
            height:250px;
            object-fit:cover;
            border-radius:10px;
            transition:0.3s;
        }

        .gallery-grid img:hover{
            transform:scale(1.05);
        }

        /* =========================
           TEACHERS
        ========================== */

        .teacher-card{
            background:white;
            border-radius:15px;
            overflow:hidden;
            text-align:center;
            box-shadow:0 5px 20px rgba(0,0,0,0.1);
            transition:0.3s;
        }

        .teacher-card:hover{
            transform:translateY(-8px);
        }

        .teacher-card img{
            height:300px;
            object-fit:cover;
        }

        .teacher-info{
            padding:1.5rem;
        }

        .teacher-info h3{
            color:var(--primary);
        }

        /* =========================
           CONTACT
        ========================== */

        .contact{
            background:var(--primary);
            color:white;
        }

        .contact-form{
            max-width:700px;
            margin:auto;
        }

        .form-group{
            margin-bottom:1.5rem;
        }

        input,
        textarea{
            width:100%;
            padding:1rem;
            border:none;
            border-radius:8px;
            font-family:inherit;
        }

        textarea{
            resize:none;
            height:150px;
        }

        .submit-btn{
            width:100%;
            padding:1rem;
            border:none;
            border-radius:8px;
            background:var(--accent);
            font-weight:600;
            cursor:pointer;
            transition:0.3s;
        }

        .submit-btn:hover{
            background:#eab308;
        }

        /* =========================
           FOOTER
        ========================== */

        footer{
            background:#052e16;
            color:white;
            text-align:center;
            padding:2rem;
        }

        .social-links a{
            color:white;
            margin:0 10px;
            text-decoration:none;
            font-size:1.3rem;
        }

        .social-links a:hover{
            color:var(--accent);
        }

        /* =========================
           DARK MODE
        ========================== */

        .dark-mode{
            background:#111827;
            color:white;
        }

        .dark-btn{
            background:var(--accent);
            border:none;
            padding:0.6rem 1rem;
            border-radius:6px;
            cursor:pointer;
            font-weight:600;
        }

        /* =========================
           ANIMATION
        ========================== */

        @keyframes fadeIn{
            from{
                opacity:0;
                transform:translateY(30px);
            }

            to{
                opacity:1;
                transform:translateY(0);
            }
        }

        /* =========================
           RESPONSIVE
        ========================== */

        @media(max-width:768px){

            nav ul{
                position:absolute;
                top:70px;
                left:0;
                width:100%;
                background:var(--primary);
                flex-direction:column;
                text-align:center;
                display:none;
                padding:1rem 0;
            }

            nav ul.show{
                display:flex;
            }

            .menu-btn{
                display:block;
            }

            .hero h1{
                font-size:2.3rem;
            }

            .hero p{
                font-size:1rem;
            }

        }

    </style>
</head>

<body>

    <!-- =========================
         HEADER
    ========================== -->

    <header>

        <div class="navbar">

            <div class="logo">
                🎓 Prasanth International School
            </div>

            <nav>

                <ul id="menu">

                    <li><a href="#home">Home</a></li>

                    <li><a href="#about">About</a></li>

                    <li><a href="#courses">Courses</a></li>

                    <li><a href="#gallery">Gallery</a></li>

                    <li><a href="#teachers">Teachers</a></li>

                    <li><a href="#contact">Contact</a></li>

                </ul>

            </nav>

            <button class="dark-btn" onclick="toggleDarkMode()">
                🌙
            </button>

            <div class="menu-btn" onclick="toggleMenu()">
                ☰
            </div>

        </div>

    </header>

    <!-- =========================
         HERO SECTION
    ========================== -->

    <section class="hero" id="home">

        <div class="hero-content">

            <h1>Welcome to Prasanth International School</h1>

            <p>
                Excellence in Education, Innovation,
                Leadership, and Future Success.
            </p>

            <button class="hero-btn" onclick="showMessage()">
                Explore More
            </button>

        </div>

    </section>

    <!-- =========================
         ABOUT
    ========================== -->

    <section id="about">

        <div class="container">

            <div class="section-title">

                <h2>About Our School</h2>

                <p>Building future leaders through quality education</p>

            </div>

            <div class="about-grid">

                <div class="about-text">

                    <h3>Why Choose Us?</h3>

                    <p>
                        We provide high-quality education with
                        modern learning methods and experienced faculty.
                    </p>

                    <p>
                        Our school focuses on academics,
                        creativity, leadership, discipline,
                        and practical learning experiences.
                    </p>

                    <p>
                        We help students become confident,
                        innovative, and globally competitive individuals.
                    </p>

                </div>

                <div class="about-image">

                    <img src="https://images.unsplash.com/photo-1509062522246-3755977927d7?q=80&w=1200&auto=format&fit=crop">

                </div>

            </div>

        </div>

    </section>

    <!-- =========================
         STATS
    ========================== -->

    <section class="stats">

        <div class="container">

            <div class="stats-grid">

                <div class="stat-box">
                    <h2>5000+</h2>
                    <p>Students</p>
                </div>

                <div class="stat-box">
                    <h2>120+</h2>
                    <p>Teachers</p>
                </div>

                <div class="stat-box">
                    <h2>20+</h2>
                    <p>Years Experience</p>
                </div>

                <div class="stat-box">
                    <h2>100%</h2>
                    <p>Student Support</p>
                </div>

            </div>

        </div>

    </section>

    <!-- =========================
         COURSES
    ========================== -->

    <section id="courses">

        <div class="container">

            <div class="section-title">

                <h2>Our Courses</h2>

                <p>Explore our top educational programs</p>

            </div>

            <div class="courses-grid">

                <!-- COURSE 1 -->

                <div class="course-card">

                    <img src="https://images.unsplash.com/photo-1509228468518-180dd4864904?q=80&w=1200&auto=format&fit=crop">

                    <div class="course-content">

                        <h3>📘 Mathematics</h3>

                        <p>
                            Learn algebra, geometry,
                            calculus, and advanced problem solving.
                        </p>

                    </div>

                </div>

                <!-- COURSE 2 -->

                <div class="course-card">

                    <img src="https://images.unsplash.com/photo-1532094349884-543bc11b234d?q=80&w=1200&auto=format&fit=crop">

                    <div class="course-content">

                        <h3>🧪 Chemistry</h3>

                        <p>
                            Understand chemical reactions,
                            practical labs, and scientific innovations.
                        </p>

                    </div>

                </div>

                <!-- COURSE 3 -->

                <div class="course-card">

                    <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1200&auto=format&fit=crop">

                    <div class="course-content">

                        <h3>💻 Computer Science</h3>

                        <p>
                            Learn coding, AI,
                            web development, and technology skills.
                        </p>

                    </div>

                </div>

                <!-- COURSE 4 -->

                <div class="course-card">

                    <img src="https://images.unsplash.com/photo-1513258496099-48168024aec0?q=80&w=1200&auto=format&fit=crop">

                    <div class="course-content">

                        <h3>🌍 Geography</h3>

                        <p>
                            Explore world maps,
                            environment, and global studies.
                        </p>

                    </div>

                </div>

            </div>

        </div>

    </section>

    <!-- =========================
         GALLERY
    ========================== -->

    <section id="gallery">

        <div class="container">

            <div class="section-title">

                <h2>Campus Gallery</h2>

                <p>Explore our beautiful campus</p>

            </div>

            <div class="gallery-grid">

                <img src="https://images.unsplash.com/photo-1523050854058-8df90110c9f1?q=80&w=1200&auto=format&fit=crop">

                <img src="https://images.unsplash.com/photo-1503676260728-1c00da094a0b?q=80&w=1200&auto=format&fit=crop">

                <img src="https://images.unsplash.com/photo-1524995997946-a1c2e315a42f?q=80&w=1200&auto=format&fit=crop">

                <img src="https://images.unsplash.com/photo-1513258496099-48168024aec0?q=80&w=1200&auto=format&fit=crop">

            </div>

        </div>

    </section>

    <!-- =========================
         TEACHERS
    ========================== -->

    <section id="teachers">

        <div class="container">

            <div class="section-title">

                <h2>Our Teachers</h2>

                <p>Meet our experienced faculty members</p>

            </div>

            <div class="courses-grid">

                <div class="teacher-card">

                    <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?q=80&w=1200&auto=format&fit=crop">

                    <div class="teacher-info">

                        <h3>Mr. John</h3>

                        <p>Mathematics Expert</p>

                    </div>

                </div>

                <div class="teacher-card">

                    <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=1200&auto=format&fit=crop">

                    <div class="teacher-info">

                        <h3>Mrs. Sophia</h3>

                        <p>Science Faculty</p>

                    </div>

                </div>

                <div class="teacher-card">

                    <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?q=80&w=1200&auto=format&fit=crop">

                    <div class="teacher-info">

                        <h3>Mr. David</h3>

                        <p>Computer Science Faculty</p>

                    </div>

                </div>

            </div>

        </div>

    </section>

    <!-- =========================
         CONTACT
    ========================== -->

    <section class="contact" id="contact">

        <div class="container">

            <div class="section-title">

                <h2 style="color:white;">Contact Us</h2>

                <p style="color:#d1fae5;">
                    We'd love to hear from you
                </p>

            </div>

            <form class="contact-form" onsubmit="submitForm(event)">

                <div class="form-group">

                    <input type="text" id="name" placeholder="Enter Your Name">

                </div>

                <div class="form-group">

                    <input type="email" id="email" placeholder="Enter Your Email">

                </div>

                <div class="form-group">

                    <textarea id="message" placeholder="Enter Your Message"></textarea>

                </div>

                <button class="submit-btn">
                    Send Message
                </button>

            </form>

        </div>

    </section>

    <!-- =========================
         FOOTER
    ========================== -->

    <footer>

        <h2>Prasanth International School</h2>

        <p>Email: info@prasanthschool.com</p>

        <p>Phone: +91 9876543210</p>

        <p>Address: Punjab, India</p>

        <div class="social-links">

            <a href="#">📘</a>

            <a href="#">📷</a>

            <a href="#">🐦</a>

            <a href="#">▶</a>

        </div>

        <p style="margin-top:1rem;">
            © 2026 All Rights Reserved
        </p>

    </footer>

    <!-- =========================
         JAVASCRIPT
    ========================== -->

    <script>

        // MOBILE MENU

        function toggleMenu(){

            document.getElementById("menu").classList.toggle("show");

        }

        // HERO BUTTON

        function showMessage(){

            alert("Welcome to Prasanth International School!");

        }

        // CONTACT FORM

        function submitForm(event){

            event.preventDefault();

            let name=document.getElementById("name").value;
            let email=document.getElementById("email").value;
            let message=document.getElementById("message").value;

            if(name==="" || email==="" || message===""){

                alert("Please fill all fields!");

                return;
            }

            alert("Message Sent Successfully!");

            document.querySelector(".contact-form").reset();

        }

        // DARK MODE

        function toggleDarkMode(){

            document.body.classList.toggle("dark-mode");

        }

    </script>

</body>
</html>
