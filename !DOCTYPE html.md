<!DOCTYPE html>  
<html lang="kk">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
    <title>Балнұрдың Қыз Ұзату Тойы</title>  
      
    <!-- Google Fonts & Font Awesome -->  
    <link rel="preconnect" href="https://googleapis.com">  
    <link rel="preconnect" href="https://gstatic.com" crossorigin>  
    <link href="https://googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">  
    <link rel="stylesheet" href="https://cloudflare.com">  
  
    <style>  
        /* CSS RESET & VARIABLES */  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
            -webkit-tap-highlight-color: transparent;  
        }  
  
        :root {  
            --gold-light: #f3e5ab;  
            --gold-medium: #d4af37;  
            --gold-dark: #aa7c11;  
            --burgundy: #58111A;  
            --burgundy-light: #801824;  
            --glass-bg: rgba(255, 255, 255, 0.07);  
            --glass-border: rgba(255, 255, 255, 0.15);  
            --glass-shadow: rgba(0, 0, 0, 0.3);  
            --text-light: #FFFFFF;  
            --font-serif: 'Playfair Display', Georgia, serif;  
            --font-sans: 'Montserrat', sans-serif;  
            --font-cursive: 'Great Vibes', cursive;  
        }  
  
        html {  
            scroll-behavior: smooth;  
            font-family: var(--font-sans);  
            background-color: #0f0507;   
            color: var(--text-light);  
            overflow-x: hidden;  
        }  
  
        body {  
            background-image:   
                radial-gradient(circle at 10% 20%, rgba(88, 17, 26, 0.2) 0%, transparent 40%),  
                radial-gradient(circle at 90% 80%, rgba(212, 175, 55, 0.1) 0%, transparent 40%);  
            background-attachment: fixed;  
        }  
  
        /* АРТҚЫ ФОН ӘШЕКЕЙЛЕРІ */  
        .decorations-container {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            pointer-events: none;  
            z-index: 1;  
            overflow: hidden;  
        }  
  
        .shanyrak-bg {  
            position: absolute;  
            width: 300px;  
            height: 300px;  
            border: 1px solid rgba(212, 175, 55, 0.15);  
            border-radius: 50%;  
            top: 5%;  
            right: -100px;  
            opacity: 0.3;  
            animation: spin 120s linear infinite;  
        }  
  
        @keyframes spin { 100% { transform: rotate(360deg); } }  
  
        /* ОРТАҚ СТИЛЬДЕР */  
        .glass-card {  
            background: var(--glass-bg);  
            backdrop-filter: blur(12px);  
            -webkit-backdrop-filter: blur(12px);  
            border: 1px solid var(--glass-border);  
            border-radius: 24px;  
            padding: 2.5rem 1.5rem;  
            box-shadow: 0 8px 32px 0 var(--glass-shadow);  
            margin: 20px auto;  
            max-width: 500px;  
            text-align: center;  
        }  
  
        .gold-text {  
            background: linear-gradient(135deg, var(--gold-light) 0%, var(--gold-medium) 50%, var(--gold-dark) 100%);  
            -webkit-background-clip: text;  
            -webkit-text-fill-color: transparent;  
            font-weight: 600;  
        }  
  
        /* 1. БАСҚЫ БЕТ (HERO SECTION) */  
        .hero {  
            padding: 3rem 1rem 1rem 1rem;  
            text-align: center;  
            position: relative;  
            z-index: 2;  
        }  
  
        .hero h3 {  
            font-family: var(--font-serif);  
            font-size: 1.1rem;  
            letter-spacing: 4px;  
            text-transform: uppercase;  
            color: var(--gold-medium);  
            margin-bottom: 10px;  
        }  
  
        .hero h1 {  
            font-family: var(--font-cursive);  
            font-size: 4.5rem;  
            line-height: 1;  
            margin-bottom: 20px;  
        }  
  
        /* СУРЕТ БЛОГЫ */  
        .photo-container {  
            width: 290px;  
            height: 390px;  
            margin: 0 auto 2rem auto;  
            border-radius: 150px 150px 20px 20px;  
            border: 2px solid var(--gold-medium);  
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);  
            overflow: hidden;  
        }  
  
        .photo-container img {  
            width: 100%;  
            height: 100%;  
            object-fit: cover;  
        }  
  
        /* ТАЙМЕР */  
        .countdown-title {  
            font-family: var(--font-serif);  
            font-size: 1.2rem;  
            margin-top: 2rem;  
            letter-spacing: 2px;  
        }  
  
        .timer-container {  
            display: flex;  
            justify-content: center;  
            gap: 15px;  
            margin: 15px auto;  
        }  
  
        .timer-block {  
            background: rgba(88, 17, 26, 0.4);  
            border: 1px solid rgba(212, 175, 55, 0.3);  
            border-radius: 12px;  
            padding: 10px;  
            min-width: 65px;  
        }  
  
        .timer-num {  
            font-size: 1.5rem;  
            font-weight: 700;  
            color: var(--gold-light);  
            display: block;  
        }  
  
        .timer-label {  
            font-size: 0.7rem;  
            text-transform: uppercase;  
            letter-spacing: 1px;  
            opacity: 0.8;  
        }  
  
        /* ТОЙ МӘЛІМЕТТЕРІ */  
        .info-section {  
            padding: 1rem;  
            position: relative;  
            z-index: 2;  
        }  
  
        .info-item {  
            margin: 1.5rem 0;  
        }  
  
        .info-item i {  
            font-size: 1.8rem;  
            color: var(--gold-medium);  
            margin-bottom: 8px;  
        }  
  
        .info-item p {  
            font-size: 1.2rem;  
            font-family: var(--font-serif);  
        }  
  
        /* 2. RSVP САУАЛНАМА ФОРМАСЫ */  
        .rsvp-section {  
            padding: 2rem 1rem 4rem 1rem;  
            position: relative;  
            z-index: 2;  
        }  
  
        .form-group {  
            margin-bottom: 20px;  
            text-align: left;  
        }  
  
        .form-group label {  
            display: block;  
            margin-bottom: 8px;  
            font-size: 0.9rem;  
            letter-spacing: 1px;  
        }  
  
        .input-text {  
            width: 100%;  
            padding: 14px;  
            border-radius: 8px;  
            border: 1px solid var(--glass-border);  
            background: rgba(255,255,255,0.1);  
            color: white;  
            font-family: var(--font-sans);  
            font-size: 1rem;  
            outline: none;  
        }  
  
        .input-text:focus {  
            border-color: var(--gold-medium);  
        }  
  
        .radio-option {  
            display: flex;  
            align-items: center;  
            background: rgba(255,255,255,0.05);  
            padding: 14px;  
            border-radius: 8px;  
            margin-bottom: 12px;  
            cursor: pointer;  
            border: 1px solid transparent;  
            transition: 0.3s;  
        }  
  
        .radio-option:hover {  
            border-color: rgba(212, 175, 55, 0.4);  
        }  
  
        .radio-option input {  
            margin-right: 12px;  
            accent-color: var(--gold-medium);  
            width: 18px;  
            height: 18px;  
        }  
  
        .btn-submit {  
            width: 100%;  
            background: linear-gradient(135deg, var(--gold-dark) 0%, var(--gold-medium) 50%, var(--gold-light) 100%);  
            color: var(--burgundy);  
            border: none;  
            padding: 16px;  
            border-radius: 30px;  
            font-size: 1rem;  
            font-weight: 700;  
            text-transform: uppercase;  
            letter-spacing: 2px;  
            cursor: pointer;  
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);  
            margin-top: 10px;  
            transition: 0.3s;  
        }  
  
        .btn-submit:hover {  
            transform: translateY(-2px);  
            box-shadow: 0 8px 25px rgba(212, 175, 55, 0.5);  
        }  
    </style>  
</head>  
<body>  
  
    <div class="decorations-container">  
        <div class="shanyrak-bg"></div>  
    </div>  
  
    <!-- БАСҚЫ БЕТ -->  
    <section class="hero">  
        <h3>Шақыру хат</h3>  
        <h1 class="gold-text">Балнұр</h1>  
        <h3>Қыз Ұзату Тойы</h3>  
          
        <!-- СУРЕТ ОРНЫ -->  
        <div class="photo-container">  
            <img src="https://pinimg.com" alt="Балнұр">  
        </div>  
  
        <!-- ТАЙМЕР -->  
        <p class="countdown-title gold-text">Тойдың басталуына қалды:</p>  
        <div class="timer-container">  
            <div class="timer-block"><span class="timer-num" id="days">00</span><span class="timer-label">Күн</span></div>  
            <div class="timer-block"><span class="timer-num" id="hours">00</span><span class="timer-label">Сағат</span></div>  
            <div class="timer-block"><span class="timer-num" id="minutes">00</span><span class="timer-label">Мин</span></div>  
            <div class="timer-block"><span class="timer-num" id="seconds">00</span><span class="timer-label">Сек</span></div>  
        </div>  
    </section>  
  
    <!-- ТОЙ МӘЛІМЕТТЕРІ -->  
    <section class="info-section">  
        <div class="glass-card">  
            <div class="info-item">  
                <i class="fa-solid fa-calendar-days"></i>  
                <p class="gold-text">27 Шілде 2027 жыл</p>  
                <p>Сейсенбі, сағат 18:00</p>  
            </div>  
            <div class="info-item">  
                <i class="fa-solid fa-hotel"></i>  
                <p class="gold-text">«Толқынай» мейрамханасы</p>  
                <p>Қадірлі қонағымыз болыңыздар!</p>  
            </div>  
        </div>  
    </section>  
  
    <!-- RSVP САУАЛНАМАСЫ -->  
    <section class="rsvp-section">  
        <div class="glass-card">  
            <h2 class="gold-text" style="font-family: var(--font-serif); margin-bottom: 20px;">Toйға келетініңізді растаңыз</h2>  
