<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ugadi Subhakankshalu</title>
    <style>
        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: #fdf5e6;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        /* --- Curtain Styles --- */
        .curtain-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 10;
            display: flex;
        }

        .curtain {
            width: 50%;
            height: 100%;
            background-color: #FFD700; /* Yellow */
            background-image: repeating-linear-gradient(to right, #FFD700, #FFC107 20px, #FFD700 40px);
            transition: transform 1.5s ease-in-out;
            box-shadow: inset 0 0 50px rgba(0,0,0,0.2);
        }

        .left-curtain { transform-origin: left; border-right: 2px solid #DAA520; }
        .right-curtain { transform-origin: right; border-left: 2px solid #DAA520; }

        /* Curtain Open State */
        .open .left-curtain { transform: translateX(-100%); }
        .open .right-curtain { transform: translateX(100%); }

        /* --- Button Style --- */
        #enter-btn {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80px;
            height: 80px;
            border-radius: 50%;
            border: none;
            background: #8B0000;
            color: white;
            font-weight: bold;
            cursor: pointer;
            z-index: 11;
            box-shadow: 0 0 15px rgba(0,0,0,0.5);
            transition: 0.3s;
        }

        #enter-btn:hover { background: #b30000; scale: 1.1; }

        /* --- Slide 2 Content --- */
        .content {
            position: relative;
            width: 100%;
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            opacity: 0;
            transition: opacity 1s;
        }

        .show-content { opacity: 1; }

        h1 { color: #d32f2f; font-size: 2.5rem; padding: 20px; z-index: 5; }

        /* --- Animations --- */
        .mango {
            position: absolute;
            top: -50px;
            font-size: 30px;
            animation: fall linear infinite;
        }

        @keyframes fall {
            to { transform: translateY(110vh) rotate(360deg); }
        }

        .cuckoo {
            position: absolute;
            top: 20%;
            font-size: 40px;
            left: -100px;
            animation: fly 6s linear infinite;
        }

        @keyframes fly {
            0% { left: -100px; transform: scaleX(1); }
            49% { transform: scaleX(1); }
            50% { left: 110%; transform: scaleX(-1); }
            99% { transform: scaleX(-1); }
            100% { left: -100px; }
        }

        .ground-leaves {
            position: absolute;
            bottom: 0;
            width: 100%;
            height: 60px;
            font-size: 24px;
            display: flex;
            justify-content: space-around;
            overflow: hidden;
        }
    </style>
</head>
<body>

    <div class="curtain-container" id="curtainWrapper">
        <div class="curtain left-curtain"></div>
        <button id="enter-btn" onclick="openCurtains()">OPEN</button>
        <div class="curtain right-curtain"></div>
    </div>

    <div class="content" id="mainContent">
        <h1>నీకు మరియు మీ కుటుంబ సభ్యులకు <br> శ్రీ పరాభవ నామ ఉగాది శుభాకాంక్షలు! 🥭🐦‍⬛</h1>
        
        <div class="cuckoo">🐦‍⬛</div>
        
        <div class="ground-leaves">
            🍃 🍂 🍃 🍂 🍃 🍂 🍃 🍂 🍃 🍂 🍃 🍂 🍃
        </div>
    </div>

    <script>
        function openCurtains() {
            document.getElementById('curtainWrapper').classList.add('open');
            document.getElementById('enter-btn').style.display = 'none';
            document.getElementById('mainContent').classList.add('show-content');
            
            // Generate falling mangoes
            for (let i = 0; i < 15; i++) {
                createMango();
            }
        }

        function createMango() {
            const mango = document.createElement('div');
            mango.className = 'mango';
            mango.innerText = '🥭';
            mango.style.left = Math.random() * 100 + 'vw';
            mango.style.animationDuration = (Math.random() * 3 + 2) + 's';
            mango.style.opacity = Math.random();
            document.body.appendChild(mango);
        }
    </script>
</body>
</html>
