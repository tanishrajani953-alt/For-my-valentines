# For-my-valentines
HEYY LOVEEE! TRYNA BE GOOD AND DOING SOMETHING BARE MINIMUM FOR YOU
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Forever Valentine</title>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Quicksand:wght@300;500&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    
    <style>
        :root {
            --dark-pink: #ff4d6d;
            --soft-pink: #ffccd5;
            --white: #ffffff;
        }

        * { box-sizing: border-box; scroll-behavior: smooth; }

        body {
            margin: 0;
            font-family: 'Quicksand', sans-serif;
            background: #fff0f3;
            overflow-x: hidden;
            color: #590d22;
        }

        /* Falling Hearts Background */
        .heart-bg {
            position: fixed; top: -10%; z-index: -1;
            user-select: none; pointer-events: none;
            animation: fall linear forwards;
        }
        @keyframes fall {
            to { transform: translateY(110vh); }
        }

        /* Navigation */
        nav {
            position: fixed; top: 0; width: 100%;
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(15px);
            display: flex; justify-content: center;
            padding: 15px; z-index: 1000;
        }
        nav a { margin: 0 15px; text-decoration: none; color: var(--dark-pink); font-weight: bold; font-size: 1.1rem; }

        /* Sections */
        section {
            min-height: 100vh;
            display: flex; flex-direction: column;
            align-items: center; justify-content: center;
            padding: 100px 20px;
        }

        /* Hero Section */
        #home {
            text-align: center;
            background: linear-gradient(rgba(255, 77, 109, 0.2), rgba(255, 255, 255, 0.1)), 
                        url('https://images.unsplash.com/photo-1518562180175-34a163b1a9a6?auto=format&fit=crop&w=1350&q=80');
            background-size: cover; background-position: center;
            width: 100%;
        }
        .hero-title { font-family: 'Dancing Script', cursive; font-size: clamp(3rem, 10vw, 6rem); color: white; text-shadow: 3px 3px 15px rgba(0,0,0,0.3); }

        /* Story Cards */
        .card {
            background: rgba(255, 255, 255, 0.8);
            backdrop-filter: blur(5px);
            padding: 40px; border-radius: 30px;
            max-width: 700px; margin: 20px;
            box-shadow: 0 10px 30px rgba(255, 77, 109, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }

        /* Gallery */
        .gallery {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px; width: 90%; max-width: 1100px;
        }
        .gallery img {
            width: 100%; height: 300px; object-fit: cover;
            border-radius: 20px; border: 10px solid white;
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
            transition: 0.4s;
        }
        .gallery img:Internal storage/Pictures/ Snapchat-232512254.jpg { transform: scale(1.05) rotate(-2deg); }

        /* The Invite */
        .invite-box { height: 400px; width: 100%; position: relative; display: flex; flex-direction: column; align-items: center; justify-content: center; }
        .btn-container { position: relative; width: 100%; height: 100px; display: flex; justify-content: center; align-items: center; }
        
        button {
            padding: 18px 45px; border-radius: 50px; border: none;
            font-size: 1.3rem; cursor: pointer; transition: 0.3s;
            font-weight: bold;
        }
        #yesBtn { background: var(--dark-pink); color: white; box-shadow: 0 8px 20px rgba(255, 77, 109, 0.4); }
        #noBtn { background: #6c757d; color: white; position: absolute; }

        /* Music Toggle */
        .music-control { position: fixed; bottom: 20px; right: 20px; z-index: 2000; background: white; padding: 10px; border-radius: 50%; cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,0.1); }
    </style>
</head>
<body>

    <nav>
        <a href="#home">Home</a>
        <a href="#story">Our Story</a>
        <a href="#photos">Memories</a>
        <a href="#ask">The Big Day</a>
    </nav>

    <section id="home">
        <h1 class="hero-title">Hey Beautiful ❤️</h1>
        <p style="color: white; font-size: 1.5rem;">I made something for you.</p>
    </section>

    <section id="story">
        <div class="card">
            <h2 style="font-family: 'Dancing Script'; font-size: 2.5rem;">Why I Love You</h2>
            <p>You can talk about her smile, her laugh, or that one time she did something silly that made you fall for her all over again.</p>
            <hr style="border: 0; border-top: 1px solid var(--soft-pink); margin: 20px 0;">
            <p><i>"In all the world, there is no heart for me like yours."</i></p>
        </div>
    </section>

    <section id="photos">
        <h2 style="font-family: 'Dancing Script'; font-size: 3rem; margin-bottom: 30px;">Our Favorite Moments</h2>
        <div class="gallery">
            <img src="https://via.placeholder.com/400x400" alt="Memory">
            <img src="https://via.placeholder.com/400x400" alt="Memory">
            <img src="https://via.placeholder.com/400x400" alt="Memory">
            <img src="https://via.placeholder.com/400x400" alt="Memory">
        </div>
    </section>

    <section id="ask">
        <div class="card" style="text-align: center;">
            <h2 style="font-size: 2.5rem;">One last thing...</h2>
            <div class="invite-box">
                <h3 id="questionText">Will you be my Valentine?</h3>
                <div class="btn-container">
                    <button id="yesBtn" onclick="celebrate()">YES!</button>
                    <button id="noBtn" onmouseover="moveButton()">No</button>
                </div>
            </div>
        </div>
    </section>

    <audio id="loveSong" loop>
        <source src="YOUR_SONG_URL_HERE.mp3" type="audio/mpeg">
    </audio>
    <div class="music-control" onclick="toggleMusic()">🎵</div>

    <script>
        // --- Falling Hearts ---
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart-bg');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.animationDuration = Math.random() * 3 + 2 + 's';
            heart.style.opacity = Math.random();
            heart.style.fontSize = Math.random() * 20 + 10 + 'px';
            document.body.appendChild(heart);
            setTimeout(() => { heart.remove(); }, 5000);
        }
        setInterval(createHeart, 300);

        // --- No Button Teleport ---
        function moveButton() {
            const btn = document.getElementById('noBtn');
            const container = document.querySelector('.btn-container');
            const x = Math.random() * (window.innerWidth - 100);
            const y = Math.random() * (window.innerHeight - 100);
            btn.style.position = 'fixed';
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }

        // --- Celebration ---
        function celebrate() {
            confetti({
                particleCount: 150,
                spread: 70,
                origin: { y: 0.6 },
                colors: ['#ff4d6d', '#ffccd5', '#ffffff']
            });
            document.querySelector('.invite-box').innerHTML = 
                "<h1 style='color: var(--dark-pink); font-size: 3rem; animation: beat 0.5s infinite;'>YAY! ❤️</h1><p>I can't wait to see you!</p>";
        }

        // --- Music Control ---
        function toggleMusic() {
            const song = document.getElementById('loveSong');
            return song.paused ? song.play() : song.pause();
        }
    </script>
</body>
</html>

    
