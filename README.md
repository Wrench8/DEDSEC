<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DEDSEC // JOIN US</title>
    <style>
        /* Kesin Siyah Arka Plan Güvencesi */
        html, body {
            background-color: #050505 !important;
            background: #050505 !important;
            color: #00ffcc !important;
            font-family: 'Courier New', Courier, monospace;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
            flex-direction: column;
        }

        /* Kocaman DedSec Başlığı */
        .title-container {
            font-size: 5rem;
            font-weight: bold;
            color: #00ffcc !important;
            text-shadow: 0 0 15px rgba(0, 255, 204, 0.6);
            letter-spacing: 15px;
            margin-bottom: 20px;
            text-align: center;
            min-height: 100px;
            display: inline-block;
        }

        /* Glitch Efekti */
        .glitch-active {
            animation: glitch 1s infinite;
        }

        /* Join Us Butonu ve Alt Panel */
        .join-panel {
            opacity: 0;
            transform: translateY(20px);
            transition: opacity 1s ease, transform 1s ease;
            text-align: center;
        }

        .join-btn {
            background: transparent !important;
            border: 2px solid #ff0055 !important;
            color: #ff0055 !important;
            padding: 15px 40px;
            font-size: 1.5rem;
            font-family: inherit;
            font-weight: bold;
            cursor: pointer;
            letter-spacing: 5px;
            border-radius: 5px;
            box-shadow: 0 0 10px rgba(255, 0, 85, 0.2);
            transition: all 0.3s ease;
        }

        .join-btn:hover {
            background-color: #ff0055 !important;
            color: #000000 !important;
            box-shadow: 0 0 25px #ff0055;
            transform: scale(1.05);
        }

        /* Üye Sayacı Alanı */
        .counter-box {
            margin-top: 25px;
            font-size: 1.2rem;
            color: #ffffff !important;
            letter-spacing: 2px;
        }

        .counter-num {
            color: #00ffcc !important;
            font-weight: bold;
            text-shadow: 0 0 8px #00ffcc;
        }

        @keyframes glitch {
            0% { transform: skew(0deg); text-shadow: 3px 2px #ff0055; }
            20% { transform: skew(-2deg); text-shadow: -3px -2px #00ffcc; }
            40% { transform: skew(1deg); }
            60% { transform: skew(-1deg); text-shadow: 2px -2px #ff0055; }
            80% { transform: skew(2deg); }
            100% { transform: skew(0deg); text-shadow: 3px 2px #ff0055; }
        }
    </style>
</head>
<body>

    <div class="title-container" id="dedsecTitle"></div>

    <div class="join-panel" id="joinPanel">
        <button class="join-btn" onclick="joinDedsec()">JOIN US</button>
        <div class="counter-box">
            TOPLAM ÜYE: <span class="counter-num" id="memberCounter">0</span>
        </div>
    </div>

    <script>
        const titleText = "DEDSEC";
        const titleContainer = document.getElementById('dedsecTitle');
        const joinPanel = document.getElementById('joinPanel');
        const memberCounter = document.getElementById('memberCounter');
        
        let charIndex = 0;

        if (!localStorage.getItem('dedsecMembers')) {
            localStorage.setItem('dedsecMembers', '1337'); 
        }
        memberCounter.innerText = localStorage.getItem('dedsecMembers');

        function typeWriter() {
            if (charIndex < titleText.length) {
                titleContainer.innerHTML += titleText.charAt(charIndex);
                charIndex++;
                setTimeout(typeWriter, 250);
            } else {
                titleContainer.classList.add('glitch-active');
                showButton();
            }
        }

        function showButton() {
            joinPanel.style.opacity = "1";
            joinPanel.style.transform = "translateY(0)";
        }

        function joinDedsec() {
            let currentMembers = parseInt(localStorage.getItem('dedsecMembers'));
            currentMembers += 1;
            
            localStorage.setItem('dedsecMembers', currentMembers);
            memberCounter.innerText = currentMembers;

            const btn = document.querySelector('.join-btn');
            btn.innerText = "SİSTEME DAHİL OLDUNUZ";
            btn.style.borderColor = "#00ffcc";
            btn.style.color = "#00ffcc";
            btn.disabled = true;
        }

        window.onload = typeWriter;
    </script>

</body>
</html>


