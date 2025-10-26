# retro_pro
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- 
      SEO Meta Tags 
      These help search engines like Google understand your site.
    -->
    <title>Lazy Projects - Domain-Specific AI Solutions</title>
    <meta name="description" content="Custom AI models, machine learning, data analysis, and automation solutions from Lazy Projects. Based in Bengaluru, India.">
    <meta name="keywords" content="domain specific ai, custom ai, machine learning, data science, freelancing, lazy projects, Bengaluru, python, tensorflow, pytorch, Dudekula Sai Mallesh">
    <meta name="author" content="Dudekula Sai Mallesh, lazyprojects.in">
    
    <!-- Retro Font (VT323) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=VT323&display=swap" rel="stylesheet">
    
    <!-- Font Awesome for Icons (LinkedIn, GitHub, etc.) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

    <!-- 
      Embedded CSS
      All styling is placed inside this <style> tag.
    -->
    <style>
        /* --- Global Setup & Variables --- */
        :root {
            --background: #050a0a;
            --foreground: #00ff41; /* Neon Green */
            --accent: #00ffff;      /* Neon Cyan */
            --shadow: #00ff4144;
            --font-main: 'VT323', monospace;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            /* Enable smooth scrolling when clicking nav links */
            scroll-behavior: smooth; 
        }

        body {
            background-color: var(--background);
            color: var(--foreground);
            font-family: var(--font-main);
            font-size: 20px;
            line-height: 1.6;
            padding: 20px;
            overflow-x: hidden;
        }

        /* --- Eye-Catchy Effects (Scanlines & Flicker) --- */
        .scanline-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            background: repeating-linear-gradient(
                transparent,
                transparent 2px,
                rgba(0, 0, 0, 0.4) 3px,
                rgba(0, 0, 0, 0.4) 3px
            );
            opacity: 0.6;
            z-index: 1000;
            animation: flicker 0.15s infinite alternate;
        }

        @keyframes flicker {
            0% { opacity: 0.5; }
            100% { opacity: 0.6; }
        }

        /* --- Main Container --- */
        .container {
            max-width: 1000px;
            margin: 20px auto;
            position: relative;
            z-index: 1;
        }

        /* --- Terminal Window Styling --- */
        .terminal-window {
            border: 2px solid var(--foreground);
            background: rgba(10, 25, 10, 0.8);
            box-shadow: 0 0 20px var(--shadow);
            backdrop-filter: blur(2px);
            /* Ensure content doesn't spill out */
            overflow: hidden; 
        }

        .window-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: var(--foreground);
            color: var(--background);
            padding: 6px 10px;
            font-weight: bold;
            font-size: 18px;
            border-bottom: 2px solid var(--foreground);
        }

        .window-buttons span {
            display: inline-block;
            width: 15px;
            height: 15px;
            border: 2px solid var(--background);
            margin-left: 5px;
            text-align: center;
            line-height: 12px;
            font-size: 14px;
            cursor: pointer;
        }
        .window-buttons .close-btn {
            background-color: #ff4141;
        }

        .terminal-nav {
            display: flex;
            justify-content: center;
            flex-wrap: wrap; /* Allow nav items to wrap on small screens */
            background: var(--background);
            border-bottom: 2px dashed var(--foreground);
            padding: 5px;
        }

        .terminal-nav a {
            color: var(--foreground);
            text-decoration: none;
            padding: 5px 15px;
            margin: 5px 10px; /* Added vertical margin for wrapping */
            transition: all 0.2s;
        }

        .terminal-nav a:hover,
        .terminal-nav a:focus {
            background: var(--foreground);
            color: var(--background);
            outline: none;
        }

        .terminal-body {
            padding: 25px;
            /* Make terminal body scrollable if content overflows */
            max-height: 80vh; 
            overflow-y: auto;
        }
        
        /* Custom scrollbar for the terminal body */
        .terminal-body::-webkit-scrollbar {
            width: 10px;
        }
        .terminal-body::-webkit-scrollbar-track {
            background: var(--background);
            border-left: 1px solid var(--foreground);
        }
        .terminal-body::-webkit-scrollbar-thumb {
            background: var(--foreground);
        }
        .terminal-body::-webkit-scrollbar-thumb:hover {
            background: var(--accent);
        }


        /* --- Section Styling --- */
        section {
            margin-bottom: 40px;
            border-bottom: 1px dashed var(--accent);
            padding-bottom: 20px;
        }

        section:last-of-type {
            border-bottom: none;
        }

        h2 {
            color: var(--accent);
            font-size: 2.5rem;
            margin-bottom: 15px;
            text-shadow: 0 0 5px var(--accent);
        }

        /* --- Hero Section & Typing --- */
        #hero {
            min-height: 250px;
        }

        .prompt-line {
            font-size: 2.8rem;
            line-height: 1.2;
            /* Allow text to wrap */
            word-wrap: break-word; 
        }

        .prompt-user {
            color: var(--accent);
        }

        .typing-cursor {
            display: inline-block;
            background: var(--foreground);
            width: 18px;
            animation: blink 1s step-end infinite;
        }

        @keyframes blink {
            50% { background: transparent; }
        }

        .hero-subtitle {
            font-size: 1.2rem;
            margin: 15px 0;
            color: #eee;
        }

        .cta-button {
            display: inline-block;
            background: transparent;
            border: 2px solid var(--foreground);
            color: var(--foreground);
            padding: 10px 20px;
            text-decoration: none;
            font-size: 1.2rem;
            margin-top: 10px;
            transition: all 0.2s;
        }

        .cta-button:hover,
        .cta-button:focus {
            background: var(--foreground);
            color: var(--background);
            box-shadow: 0 0 15px var(--shadow);
            outline: none;
        }

        /* --- Services Section --- */
        .service-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .service-card {
            border: 2px solid var(--foreground);
            padding: 20px;
            background: rgba(0, 255, 65, 0.05);
            transition: all 0.2s ease-in-out;
        }
        
        .service-card:hover {
            background: rgba(0, 255, 65, 0.15);
            transform: translateY(-5px);
            box-shadow: 0 0 10px var(--shadow);
        }

        .service-card h3 {
            color: var(--accent);
            margin-bottom: 10px;
            font-size: 1.5rem;
        }

        /* --- Proof of Work Section --- */
        .proof-list {
            list-style: none;
        }

        .proof-list li {
            margin-bottom: 15px;
            font-size: 1.1rem;
            display: flex; /* Align icon and text */
        }

        .file-icon {
            color: var(--accent);
            margin-right: 10px;
            font-weight: bold;
            flex-shrink: 0; /* Prevent icon from shrinking */
        }
        
        .proof-list li strong {
            color: var(--accent);
            margin-right: 5px;
        }

        /* --- Contact & Footer --- */
        .contact-list {
            list-style: none;
            margin-bottom: 20px;
        }
        .contact-list li {
            margin-bottom: 10px;
            font-size: 1.2rem;
            display: flex;
            flex-wrap: wrap; /* Allow wrapping for long content */
        }
        .contact-label {
            color: var(--accent);
            width: 80px;
            display: inline-block;
            flex-shrink: 0;
        }
        .contact-list a {
            color: var(--foreground);
            text-decoration: none;
            word-break: break-all; /* Break long links */
        }
        .contact-list a:hover {
            text-decoration: underline;
            background-color: var(--foreground);
            color: var(--background);
        }

        .social-links {
            margin-top: 20px;
        }
        
        .social-links a {
            color: var(--foreground);
            font-size: 2rem;
            margin-right: 20px;
            transition: all 0.2s;
        }
        .social-links a:hover {
            color: var(--accent);
            text-shadow: 0 0 10px var(--accent);
            transform: scale(1.1);
        }

        footer {
            text-align: center;
            border-top: 2px solid var(--foreground);
            padding-top: 20px;
            color: #aaa;
            font-size: 0.9rem;
        }

        /* --- Responsive Design --- */
        @media (max-width: 768px) {
            body {
                font-size: 18px;
                padding: 10px;
            }
            .container {
                margin: 10px auto;
                width: 100%;
            }
            .prompt-line {
                font-size: 1.8rem;
            }
            .typing-cursor {
                width: 12px;
            }
            h2 {
                font-size: 2rem;
            }
            .terminal-nav {
                flex-direction: column;
                align-items: center;
            }
            .terminal-nav a {
                margin: 5px 0;
                width: 90%;
                text-align: center;
            }
            .terminal-body {
                padding: 15px;
            }
            .contact-list li {
                font-size: 1rem;
            }
            .contact-label {
                width: 100%; /* Stack label on top of value */
                margin-bottom: 5px;
            }
        }
    </style>
</head>
<body>
    <!-- This overlay creates the retro scanline effect -->
    <div class="scanline-overlay"></div>

    <div class="container">
        <!-- The Terminal Window Frame -->
        <div class="terminal-window">
            <header class="window-bar">
                <div class="window-title">C:\> lazyprojects.in --TERMINAL</div>
                <div class="window-buttons">
                    <span>_</span>
                    <span>❐</span>
                    <span class="close-btn">X</span>
                </div>
            </header>
            
            <nav class="terminal-nav">
                <a href="#hero">[ HOME ]</a>
                <a href="#services">[ SERVICES ]</a>
                <a href="#proof">[ PROOF_OF_WORK ]</a>
                <a href="#contact">[ CONTACT ]</a>
            </nav>

            <main class="terminal-body">
                <!-- Hero Section -->
                <section id="hero">
                    <div class="prompt-line">
                        <span class="prompt-user">guest@lazyprojects:~$</span>
                        <span id="typing-text"></span>
                        <span class="typing-cursor">_</span>
                    </div>
                    <p class="hero-subtitle">
                        Custom Machine Learning Models, Statistical Analysis, and AI-Powered Automation
                        tailored to *your* specific domain.
                    </p>
                    <a href="#contact" class="cta-button">[ Discuss Your Project > ]</a>
                </section>

                <!-- Services Section -->
                <section id="services">
                    <h2>// SERVICES_OFFERED</h2>
                    <div class="service-grid">
                        <div class="service-card">
                            <h3>01. Custom ML Model Development</h3>
                            <p>From image recognition to complex data processing. We build and train models (using Scikit-learn, TensorFlow, PyTorch) on your unique data.</p>
                        </div>
                        <div class="service-card">
                            <h3>02. Data & Statistical Analysis</h3>
                            <p>Uncover hidden insights. We provide deep statistical analysis, feature engineering, and clear data visualization to drive your business decisions.</p>
                        </div>
                        <div class="service-card">
                            <h3>03. AI Application Deployment</h3>
                            <p>We don't just build models; we deploy them. Full-stack application development using Python, Flask, and cloud platforms like AWS (EC2, RDS).</p>
                        </div>
                    </div>
                </section>

                <!-- Proof of Work Section -->
                <section id="proof">
                    <h2>// PROOF_OF_WORK (CASE_FILES)</h2>
                    <p>We don't just talk; we build. Here are examples of our capabilities.</p>
                    <ul class="proof-list">
                        <li>
                            <span class="file-icon">[IMG]</span>
                            <div>
                                <strong>Comparative Study (Image Recognition):</strong> Analyzed feature engineering (GLCM vs. DCT) to optimize model performance for image recognition. (Published: INCET 2024).
                            </div>
                        </li>
                        <li>
                            <span class="file-icon">[NET]</span>
                            <div>
                                <strong>Cloud-Deployed Chatbot:</strong> Developed and deployed an anonymous chat application using AWS EC2 for compute and RDS for database management.
                            </div>
                        </li>
                        <li>
                            <span class="file-icon">[SYS]</span>
                            <div>
                                <strong>Python Data Capture System:</strong> Engineered a Python-based tool to programmatically capture data and transmit it to a remote server. (Published: ICTCS 2024).
                            </div>
                        </li>
                    </ul>
                </section>

                <!-- Contact Section -->
                <section id="contact">
                    <h2>// GET_IN_TOUCH</h2>
                    <p>Ready to solve a problem? Let's connect.</p>
                    <ul class="contact-list">
                        <li>
                            <span class="contact-label">MAIL:</span>
                            <a href="mailto:dudekulasaimallesh@gmail.com">dudekulasaimallesh@gmail.com</a>
                        </li>
                        <li>
                            <span class="contact-label">CALL:</span>
                            <a href="tel:+919494507173">+91-9494507173</a>
                        </li>
                        <li>
                            <span class="contact-label">LOC:</span>
                            <span>Bengaluru, India</span>
                        </li>
                    </ul>
                    <div class="social-links">
                        <a href="https://www.linkedin.com/in/dudekula-saimallesh/" target="_blank" rel="noopener noreferrer" title="LinkedIn"><i class="fa-brands fa-linkedin"></i></a>
                        <a href="https://github.com/DudekulaSaiMallesh31" target="_blank" rel="noopener noreferrer" title="GitHub"><i class="fa-brands fa-github"></i></a>
                        <a href="https://engineeringprojecthub.blogspot.com/" target="_blank" rel="noopener noreferrer" title="Blogger"><i class="fa-brands fa-blogger-b"></i></a>
                        <a href="https://www.instagram.com/saimallesh.d" target="_blank" rel="noopener noreferrer" title="Instagram"><i class="fa-brands fa-instagram"></i></a>
                    </div>
                </section>

                <footer>
                    <p>Copyright &copy; 2025 lazyprojects.in. All rights reserved.</p>
                    <p>INIT_SUCCESS... SYSTEM_READY</p>
                </footer>
            </main>
        </div>
    </div>

    <!-- 
      Embedded JavaScript
      All interactivity is placed inside this <script> tag.
    -->
    <script>
        document.addEventListener("DOMContentLoaded", function() {
            
            // Configuration for the typing effect
            const typingElement = document.getElementById("typing-text");
            // Text to be typed
            const textToType = "We build domain-specific AI."; 
            // Text to be deleted (empty in this case, but could be set)
            const textToDelete = ""; 
            
            const typingSpeed = 100; // milliseconds per character
            const deletingSpeed = 50; // milliseconds per character
            const delayBeforeDelete = 2000; // delay before starting to delete
            const delayBeforeTyping = 500; // delay before starting to type

            let charIndex = 0;
            let isDeleting = false;

            function type() {
                const currentText = isDeleting ? textToDelete : textToType;
                const currentSpeed = isDeleting ? deletingSpeed : typingSpeed;

                if (isDeleting) {
                    // Deleting text
                    typingElement.textContent = currentText.substring(0, charIndex - 1);
                    charIndex--;
                } else {
                    // Typing text
                    typingElement.textContent = currentText.substring(0, charIndex + 1);
                    charIndex++;
                }

                // Check if text is fully typed or deleted
                if (!isDeleting && charIndex === currentText.length) {
                    // Finished typing
                    // If you want it to delete and re-type, uncomment the next lines
                    // setTimeout(() => isDeleting = true, delayBeforeDelete);
                } else if (isDeleting && charIndex === 0) {
                    // Finished deleting
                    isDeleting = false;
                    setTimeout(type, delayBeforeTyping);
                    return; // exit function to wait for delay
                }

                // Continue typing/deleting
                setTimeout(type, currentSpeed);
            }

            // Start the typing animation on page load
            setTimeout(type, delayBeforeTyping);
        });
    </script>
</body>
</html>
