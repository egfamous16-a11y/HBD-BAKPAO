<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy 20th Birthday, My Love</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&family=Pacifico&display=swap');
        
        :root {
            --primary-pink: #ffd1dc;
            --secondary-pink: #f8c3cd;
            --accent-lavender: #e6e6fa;
            --accent-champagne: #f7e7ce;
            --text-dark: #aa336a;
        }
        
        body {
            font-family: 'Montserrat', sans-serif;
            background-color: #fff9fb;
            color: var(--text-dark);
            overflow-x: hidden;
            margin: 0;
            padding: 0;
        }
        
        .hero-title {
            font-family: 'Pacifico', cursive;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        .nav-link {
            transition: all 0.3s ease;
            border-bottom: 2px solid transparent;
        }
        
        .nav-link:hover {
            color: var(--text-dark);
            border-bottom-color: var(--text-dark);
        }
        
        .heart {
            position: absolute;
            pointer-events: none;
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; }
            100% { transform: translateY(-100vh) rotate(360deg); opacity: 0; }
        }
        
        .photo-frame {
            transition: all 0.3s ease;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
            border: 8px solid white;
            transform: rotate(-2deg);
        }
        
        .photo-frame:hover {
            transform: scale(1.05) rotate(0deg);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
        }
        
        .message-box {
            background: linear-gradient(135deg, #ffffff 0%, #fff9fb 100%);
            border-radius: 20px;
            box-shadow: 0 8px 20px rgba(170, 51, 106, 0.1);
            transition: all 0.3s ease;
        }
        
        .message-box:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 25px rgba(170, 51, 106, 0.15);
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary-pink) 0%, var(--secondary-pink) 100%);
            transition: all 0.3s ease;
        }
        
        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(170, 51, 106, 0.2);
        }
        
        .floating {
            animation: floating 3s ease-in-out infinite;
        }
        
        @keyframes floating {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-15px); }
            100% { transform: translateY(0px); }
        }
        
        .countdown-box {
            background: white;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
            padding: 20px;
            text-align: center;
            min-width: 80px;
        }
        
        .countdown-number {
            font-size: 2rem;
            font-weight: bold;
            color: var(--text-dark);
        }
        
        .countdown-label {
            font-size: 0.875rem;
            color: #666;
            margin-top: 5px;
        }
        
        /* Fancy message box */
        .special-message-box {
            background: linear-gradient(135deg, #fff0f5 0%, #ffeef4 100%);
            border-radius: 20px;
            border: 3px solid var(--accent-champagne);
            box-shadow: 0 15px 30px rgba(170, 51, 106, 0.1);
            padding: 30px;
            position: relative;
            overflow: hidden;
        }
        
        .special-message-box::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 5px;
            background: linear-gradient(90deg, var(--primary-pink), var(--secondary-pink), var(--accent-lavender));
        }

        /* Responsive adjustments */
        @media (max-width: 768px) {
            .hero-title {
                font-size: 2.5rem !important;
            }
            
            .section-title {
                font-size: 1.8rem !important;
            }
        }
    </style>
</head>
<body class="relative">
    <!-- Floating hearts background -->
    <div id="hearts-container"></div>
    
    <!-- Navigation - Removed sticky positioning -->
    <nav class="bg-white bg-opacity-90 backdrop-filter backdrop-blur-lg w-full shadow-md">
        <div class="container mx-auto px-6 py-3">
            <div class="flex justify-between items-center">
                <div class="text-2xl font-bold" style="color: var(--text-dark);">Happy 20th Brigitta Cecelia (My Bakpao)</div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="nav-link">Home</a>
                    <a href="#memories" class="nav-link">Our Memories</a>
                    <a href="#wishes" class="nav-link">My Wishes</a>
                </div>
                <button class="md:hidden focus:outline-none">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
        </div>
    </nav>
    
    <!-- Home Section -->
    <section id="home" class="min-h-screen flex items-center justify-center px-4" style="background: linear-gradient(135deg, var(--primary-pink) 0%, var(--accent-lavender) 100%);">
        <div class="container mx-auto flex flex-col md:flex-row items-center justify-between">
            <div class="md:w-1/2 mb-12 md:mb-0 px-4">
                <h1 class="hero-title text-5xl md:text-6xl mb-6" style="color: var(--text-dark);">Happy <span class="text-6xl md:text-7xl" style="color: #d23c67;">20th</span> Birthday!</h1>
                <p class="text-lg mb-8">To the most amazing person in my life, may your special day be as wonderful as you are.</p>
                <button class="btn-primary text-white px-8 py-3 rounded-full font-semibold">Discover More</button>
            </div>
            <div class="md:w-1/2 relative">
                <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/5ad863db-0ba2-4e08-89de-d0e17a2c16ec.png" alt="A romantic illustration of a couple sitting together under the stars with sparkling lights around them" class="w-full h-auto rounded-lg shadow-xl floating">
                <div class="absolute -bottom-6 -right-6 bg-white p-4 rounded-full shadow-lg">
                    <div class="bg-pink-200 w-20 h-20 rounded-full flex items-center justify-center">
                        <span class="text-3xl" style="color: var(--text-dark);">20</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Memories Section -->
    <section id="memories" class="py-20 px-4 bg-white">
        <div class="container mx-auto">
            <h2 class="section-title text-3xl md:text-4xl font-bold text-center mb-16" style="color: var(--text-dark);">Our Precious Memories</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mb-12">
                <!-- Memory 1 -->
                <div class="photo-frame bg-pink-50 p-4 rounded-xl">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/4889ee24-fb89-4579-975f-1ffd8bcc72e0.png" alt="Happy couple laughing together during a sunny day in the park" class="w-full h-64 object-cover rounded-lg mb-4">
                    <h3 class="text-xl font-semibold mb-2">Our First Date</h3>
                    <p class="text-gray-600">Remember when we were so nervous but couldn't stop laughing?</p>
                    <div class="mt-4 flex justify-end">
                        <span class="text-xs text-pink-300">April 5, 2022</span>
                    </div>
                </div>
                
                <!-- Memory 2 -->
                <div class="photo-frame bg-pink-50 p-4 rounded-xl">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/2e48e3a4-62fc-4d2b-8166-2c9cebc0d2ab.png" alt="Couple holding hands at the beach during sunset with golden light reflecting on the water" class="w-full h-64 object-cover rounded-lg mb-4">
                    <h3 class="text-xl font-semibold mb-2">Beach Sunset</h3>
                    <p class="text-gray-600">That magical evening when the sky painted itself just for us.</p>
                    <div class="mt-4 flex justify-end">
                        <span class="text-xs text-pink-300">July 18, 2022</span>
                    </div>
                </div>
                
                <!-- Memory 3 -->
                <div class="photo-frame bg-pink-50 p-4 rounded-xl">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/e2feae48-33c0-4c74-8d53-e141404cd50f.png" alt="Couple celebrating anniversary with cake and candles in a cozy home setting" class="w-full h-64 object-cover rounded-lg mb-4">
                    <h3 class="text-xl font-semibold mb-2">1st Anniversary</h3>
                    <p class="text-gray-600">Our first year together, full of love and sweet moments.</p>
                    <div class="mt-4 flex justify-end">
                        <span class="text-xs text-pink-300">January 14, 2023</span>
                    </div>
                </div>
                
                <!-- Memory 4 -->
                <div class="photo-frame bg-pink-50 p-4 rounded-xl">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/119c8a24-0d44-4df6-9b4d-444987b0b53f.png" alt="Couple smiling for a selfie in a romantic restaurant setting" class="w-full h-64 object-cover rounded-lg mb-4">
                    <h3 class="text-xl font-semibold mb-2">Date Night</h3>
                    <p class="text-gray-600">That fancy dinner where we couldn't stop giggling like kids.</p>
                    <div class="mt-4 flex justify-end">
                        <span class="text-xs text-pink-300">March 2, 2023</span>
                    </div>
                </div>
                
                <!-- Memory 5 -->
                <div class="photo-frame bg-pink-50 p-4 rounded-xl">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/50bccf8f-220a-4460-b4da-c5677c6e8538.png" alt="Couple enjoying a cozy movie night with popcorn and blankets" class="w-full h-64 object-cover rounded-lg mb-4">
                    <h3 class="text-xl font-semibold mb-2">Movie Nights</h3>
                    <p class="text-gray-600">Our tradition of bad movie impressions and stolen popcorn.</p>
                    <div class="mt-4 flex justify-end">
                        <span class="text-xs text-pink-300">October 15, 2023</span>
                    </div>
                </div>
                
                <!-- Memory 6 -->
                <div class="photo-frame bg-pink-50 p-4 rounded-xl">
                    <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/7f2101e3-b527-4e23-8697-3f4f51f0c669.png" alt="Couple walking hand in hand through autumn leaves in a park" class="w-full h-64 object-cover rounded-lg mb-4">
                    <h3 class="text-xl font-semibold mb-2">Autumn Walks</h3>
                    <p class="text-gray-600">Crunching leaves and warm hugs on chilly evenings.</p>
                    <div class="mt-4 flex justify-end">
                        <span class="text-xs text-pink-300">November 5, 2023</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Wishes Section -->
    <section id="wishes" class="py-20 px-4" style="background: linear-gradient(135deg, var(--accent-lavender) 0%, var(--accent-champagne) 100%);">
        <div class="container mx-auto">
            <h2 class="section-title text-3xl md:text-4xl font-bold text-center mb-16" style="color: var(--text-dark);">My Heartfelt Wishes for You</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <!-- Wish 1 -->
                <div class="message-box p-8">
                    <div class="flex items-center mb-6">
                        <div class="bg-pink-200 w-12 h-12 rounded-full flex items-center justify-center mr-4">
                            <span class="text-xl">💖</span>
                        </div>
                        <h3 class="text-xl font-semibold">Happiness</h3>
                    </div>
                    <p class="text-gray-700">May your life be filled with endless joy and laughter, just like the happiness you bring to my life every day.</p>
                </div>
                
                <!-- Wish 2 -->
                <div class="message-box p-8">
                    <div class="flex items-center mb-6">
                        <div class="bg-pink-200 w-12 h-12 rounded-full flex items-center justify-center mr-4">
                            <span class="text-xl">🌟</span>
                        </div>
                        <h3 class="text-xl font-semibold">Success</h3>
                    </div>
                    <p class="text-gray-700">May all your dreams come true and may you achieve everything you set your heart on.</p>
                </div>
                
                <!-- Wish 3 -->
                <div class="message-box p-8">
                    <div class="flex items-center mb-6">
                        <div class="bg-pink-200 w-12 h-12 rounded-full flex items-center justify-center mr-4">
                            <span class="text-xl">🌷</span>
                        </div>
                        <h3 class="text-xl font-semibold">Love</h3>
                    </div>
                    <p class="text-gray-700">May you always feel cherished and loved, not just by me but by everyone whose life you touch.</p>
                </div>
                
                <!-- Wish 4 -->
                <div class="message-box p-8">
                    <div class="flex items-center mb-6">
                        <div class="bg-pink-200 w-12 h-12 rounded-full flex items-center justify-center mr-4">
                            <span class="text-xl">🌎</span>
                        </div>
                        <h3 class="text-xl font-semibold">Adventure</h3>
                    </div>
                    <p class="text-gray-700">May you experience all the wonderful adventures this world has to offer, and may I be there to share them with you.</p>
                </div>
            </div>
            
            <div class="mt-16 text-center">
                <div class="max-w-3xl mx-auto">
                    <h3 class="text-2xl font-semibold mb-6" style="color: var(--text-dark);">A Special Message Just For You</h3>
                    <div class="special-message-box">
                        <div class="text-center mb-6">
                            <span class="text-4xl">💌</span>
                        </div>
                        <p class="text-lg leading-relaxed italic text-gray-700">
                            "On your 20th birthday, I want you to know how much you mean to me. Every moment with you is a treasure, and I look forward to creating countless more memories together. You're not just my love, you're my greatest blessing."
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Countdown Section -->
    <section id="countdown" class="py-20 px-4 bg-white">
        <div class="container mx-auto text-center">
            <h2 class="section-title text-3xl md:text-4xl font-bold mb-6" style="color: var(--text-dark);">Birthday Countdown</h2>
            <p class="text-lg mb-12">Until we celebrate together!</p>
            
            <div class="flex justify-center space-x-4 md:space-x-8 mb-12">
                <div class="countdown-box">
                    <div class="countdown-number" id="days">00</div>
                    <div class="countdown-label">Days</div>
                </div>
                <div class="countdown-box">
                    <div class="countdown-number" id="hours">00</div>
                    <div class="countdown-label">Hours</div>
                </div>
                <div class="countdown-box">
                    <div class="countdown-number" id="minutes">00</div>
                    <div class="countdown-label">Minutes</div>
                </div>
                <div class="countdown-box">
                    <div class="countdown-number" id="seconds">00</div>
                    <div class="countdown-label">Seconds</div>
                </div>
            </div>
            
            <div class="max-w-2xl mx-auto bg-pink-50 rounded-xl p-8">
                <h3 class="text-2xl font-semibold mb-4" style="color: var(--text-dark);">Ready for the Celebration!</h3>
                <p class="mb-6">Let me know what would make your birthday extra special.</p>
                
                <form id="birthdayForm" class="space-y-4 text-left">
                    <div>
                        <label class="block text-gray-700 mb-2">Favorite Cake Flavor</label>
                        <select id="cakeFlavor" class="w-full px-4 py-2 rounded-lg border border-pink-200 focus:outline-none focus:ring-2 focus:ring-pink-300">
                            <option>Chocolate</option>
                            <option>Vanilla</option>
                            <option>Strawberry</option>
                            <option>Red Velvet</option>
                        </select>
                    </div>
                    
                    <div>
                        <label class="block text-gray-700 mb-2">Special Birthday Wish</label>
                        <textarea id="birthdayWish" class="w-full px-4 py-2 rounded-lg border border-pink-200 focus:outline-none focus:ring-2 focus:ring-pink-300" rows="3" placeholder="What would make your day perfect?"></textarea>
                    </div>
                    
                    <button type="submit" class="btn-primary text-white px-8 py-3 rounded-full font-semibold">Send to WhatsApp</button>
                </form>
            </div>
        </div>
    </section>
    
    <!-- Footer -->
    <footer class="py-12 px-4" style="background-color: var(--text-dark); color: white;">
        <div class="container mx-auto">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-6 md:mb-0">
                    <h3 class="text-2xl font-bold mb-2">Happy 20th Birthday</h3>
                    <p class="opacity-80">For the most special person in my life</p>
                </div>
                
                <div class="flex space-x-6">
                    <a href="#" class="hover:text-pink-200 transition duration-300">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
                        </svg>
                    </a>
                    <a href="#" class="hover:text-pink-200 transition duration-300">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path d="M22.675 0h-21.35c-.732 0-1.325.593-1.325 1.325v21.351c0 .731.593 1.324 1.325 1.324h11.495v-9.294h-3.128v-3.622h3.128v-2.671c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12v9.293h6.116c.73 0 1.323-.593 1.323-1.325v-21.35c0-.732-.593-1.325-1.325-1.325z"/>
                        </svg>
                    </a>
                    <a href="#" class="hover:text-pink-200 transition duration-300">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                            <path d="M23.953 4.57a10 10 0 01-2.825.775 4.958 4.958 0 002.163-2.723c-.951.555-2.005.959-3.127 1.184a4.92 4.92 0 00-8.384 4.482C7.69 8.095 4.067 6.13 1.64 3.162a4.822 4.822 0 00-.666 2.475c0 1.71.87 3.213 2.188 4.096a4.904 4.904 0 01-2.228-.616v.06a4.923 4.923 0 003.946 4.827 4.996 4.996 0 01-2.212.085 4.936 4.936 0 004.604 3.417 9.867 9.867 0 01-6.102 2.105c-.39 0-.779-.023-1.17-.067a13.995 13.995 0 007.557 2.209c9.053 0 13.998-7.496 13.998-13.985 0-.21 0-.42-.015-.63A9.935 9.935 0 0024 4.59z"/>
                        </svg>
                    </a>
                </div>
            </div>
            
            <div class="border-t border-opacity-20 mt-8 pt-8 text-center">
                <p>Made with ❤️ for your special day</p>
            </div>
        </div>
    </footer>
    
    <script>
        // Create floating hearts
        function createHearts() {
            const container = document.getElementById('hearts-container');
            for (let i = 0; i < 15; i++) {
                const heart = document.createElement('div');
                heart.classList.add('heart');
                heart.innerHTML = '❤️';
                heart.style.left = Math.random() * 100 + 'vw';
                heart.style.fontSize = (Math.random() * 20 + 10) + 'px';
                heart.style.opacity = Math.random() * 0.5 + 0.3;
                heart.style.animationDuration = (Math.random() * 15 + 5) + 's';
                container.appendChild(heart);
            }
        }
        
        // Handle form submission to WhatsApp
        document.getElementById('birthdayForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const cakeFlavor = document.getElementById('cakeFlavor').value;
            const birthdayWish = document.getElementById('birthdayWish').value;
            
            // Ganti nomor WhatsApp di bawah dengan nomor WhatsApp Anda (format: 628xxxxxxxxxx)
            const phoneNumber = '6282276451165'; // Ubah dengan nomor WhatsApp Anda
            
            // Buat pesan untuk WhatsApp
            const message = `🎂 Birthday Wish Form 🎂\n\n` +
                          `Favorite Cake Flavor: ${cakeFlavor}\n\n` +
                          `Special Birthday Wish:\n${birthdayWish || 'No special wish provided'}\n\n` +
                          `Happy 20th Birthday! 🎉`;
            
            // Encode pesan untuk URL
            const encodedMessage = encodeURIComponent(message);
            
            // Buat URL WhatsApp
            const whatsappUrl = `https://wa.me/${phoneNumber}?text=${encodedMessage}`;
            
            // Buka WhatsApp
            window.open(whatsappUrl, '_blank');
        });
        
        // Countdown function
        function updateCountdown() {
            // Set the birthday date (YYYY, MM-1, DD)
            const birthdayDate = new Date(new Date().getFullYear(), 11, 20); // Assuming December 20
            
            const now = new Date();
            if (now.getMonth() === 11 && now.getDate() > 20) {
                birthdayDate.setFullYear(birthdayDate.getFullYear() + 1);
            }
            
            const diff = birthdayDate - now;
            
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((diff % (1000 * 60)) / 1000);
            
            document.getElementById('days').textContent = days.toString().padStart(2, '0');
            document.getElementById('hours').textContent
