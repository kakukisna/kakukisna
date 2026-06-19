Berikut adalah kode HTML untuk program biodata dengan nama pixel font dan emoji, lengkap dengan tombol menuju proyekmu:

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Biodata Kayla Hana Salsabila 🎨✨</title>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #fce4ec, #f3e5f5, #e8eaf6);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            padding: 20px;
            background-image: 
                radial-gradient(circle at 20% 80%, rgba(255, 182, 193, 0.3) 0%, transparent 50%),
                radial-gradient(circle at 80% 20%, rgba(186, 104, 200, 0.2) 0%, transparent 50%),
                radial-gradient(circle at 50% 50%, rgba(255, 215, 0, 0.15) 0%, transparent 60%);
        }

        .card {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(20px);
            border-radius: 30px;
            padding: 40px 35px;
            max-width: 550px;
            width: 100%;
            box-shadow: 
                0 20px 60px rgba(0, 0, 0, 0.1),
                0 0 0 1px rgba(255, 255, 255, 0.5) inset,
                0 0 40px rgba(255, 182, 193, 0.2);
            border: 3px solid rgba(255, 182, 193, 0.4);
            text-align: center;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 
                0 30px 70px rgba(0, 0, 0, 0.15),
                0 0 0 1px rgba(255, 255, 255, 0.6) inset,
                0 0 50px rgba(255, 182, 193, 0.3);
        }

        .avatar {
            font-size: 80px;
            margin-bottom: 15px;
            animation: float 3s ease-in-out infinite;
            filter: drop-shadow(0 10px 15px rgba(0, 0, 0, 0.1));
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        .pixel-name {
            font-family: 'Press Start 2P', cursive;
            font-size: 1.2rem;
            color: #6a1b9a;
            text-shadow: 
                2px 2px 0px #f8bbd0,
                3px 3px 0px rgba(0,0,0,0.1);
            line-height: 1.8;
            letter-spacing: 1px;
            margin: 20px 0;
            word-break: break-word;
            background: linear-gradient(45deg, #8e24aa, #d81b60);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            filter: drop-shadow(2px 2px 2px rgba(0,0,0,0.2));
        }

        .info-box {
            background: rgba(255, 255, 255, 0.7);
            border-radius: 20px;
            padding: 25px;
            margin: 20px 0;
            border: 2px dashed #e1bee7;
            text-align: left;
        }

        .info-item {
            display: flex;
            align-items: center;
            gap: 12px;
            margin: 15px 0;
            font-size: 1rem;
            color: #4a148c;
            flex-wrap: wrap;
        }

        .emoji-bullet {
            font-size: 1.5rem;
            min-width: 35px;
            text-align: center;
        }

        .label {
            font-weight: 700;
            color: #6a1b9a;
            min-width: 100px;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .value {
            color: #333;
            background: rgba(255, 255, 255, 0.8);
            padding: 5px 12px;
            border-radius: 15px;
            font-weight: 500;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .motivation-box {
            background: linear-gradient(135deg, #fff9c4, #ffecb3);
            border-radius: 20px;
            padding: 20px;
            margin: 20px 0;
            border: 2px solid #ffb74d;
            position: relative;
        }

        .motivation-box::before {
            content: "💬";
            font-size: 30px;
            position: absolute;
            top: -15px;
            left: 20px;
            background: white;
            border-radius: 50%;
            padding: 5px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        .motivation-text {
            font-style: italic;
            color: #5d4037;
            font-weight: 600;
            font-size: 1rem;
            margin-top: 5px;
            line-height: 1.5;
        }

        .btn-project {
            display: inline-block;
            background: linear-gradient(135deg, #7c4dff, #448aff);
            color: white;
            text-decoration: none;
            padding: 15px 30px;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.1rem;
            margin-top: 15px;
            transition: all 0.3s ease;
            box-shadow: 0 8px 20px rgba(68, 138, 255, 0.3);
            border: none;
            cursor: pointer;
            letter-spacing: 0.5px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-project:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 25px rgba(68, 138, 255, 0.5);
            background: linear-gradient(135deg, #651fff, #2979ff);
        }

        .btn-project:active {
            transform: translateY(0px);
            box-shadow: 0 4px 10px rgba(68, 138, 255, 0.4);
        }

        .stars {
            font-size: 1.2rem;
            letter-spacing: 3px;
            margin: 10px 0;
            color: #ffb300;
        }

        @media (max-width: 480px) {
            .pixel-name {
                font-size: 0.8rem;
            }
            .card {
                padding: 25px 20px;
            }
        }
    </style>
</head>
<body>
    <div class="card">
        <!-- Avatar dengan emoji -->
        <div class="avatar">🎨👩‍🎨✨</div>
        
        <!-- Nama dengan font pixel -->
        <h1 class="pixel-name">
            ✧ KAYLA HANA<br>SALSABILA ✧
        </h1>
        
        <div class="stars">⭐🌟✨🌟⭐</div>

        <!-- Info Biodata -->
        <div class="info-box">
            <div class="info-item">
                <span class="emoji-bullet">🎂</span>
                <span class="label">Lahir</span>
                <span class="value">16 Januari 2013</span>
            </div>
            
            <div class="info-item">
                <span class="emoji-bullet">🎨📚✍️</span>
                <span class="label">Hobi</span>
                <span class="value">Menggambar, Membaca, Menulis</span>
            </div>
            
            <div class="info-item">
                <span class="emoji-bullet">💖🌟</span>
                <span class="label">Cita-cita</span>
                <span class="value">Pelukis, Penulis, Guru, VTuber 🎤</span>
            </div>
        </div>

        <!-- Motivasi -->
        <div class="motivation-box">
            <p class="motivation-text">
                🔥 "Tetap jadi VTuber walau rawan terdoxing!" 🔥<br>
                <span style="font-size: 0.85rem; opacity: 0.8;">— Keep creating, stay safe, shine bright! ✨</span>
            </p>
        </div>

        <!-- Tombol Projek -->
        <a href="https://kakukisna.github.io/pixels-town/" target="_blank" rel="noopener noreferrer" class="btn-project">
            🏙️ Kunjungi Pixels Town 🎮
            <span style="font-size: 1.3rem;">➡️</span>
        </a>

        <div style="margin-top: 20px; font-size: 0.75rem; color: #9c27b0; opacity: 0.7;">
            🎀 • Kayla's Biodata • 2024 • 🎀
        </div>
    </div>
</body>
</html>
```

### Fitur yang ditampilkan:
- **Nama pixel font** menggunakan Google Fonts "Press Start 2P" dengan gradien warna ungu-merah muda yang imut
- **Emoji sesuai biodata**: 🎂 untuk ulang tahun, 🎨📚✍️ untuk hobi, 💖 untuk cita-cita, 🎤 untuk VTuber
- **Animasi avatar** melayang-layang di bagian atas
- **Kartu biodata** dengan efek glassmorphism dan gradien warna pastel
- **Kotak motivasi** khusus dengan quote "Tetap jadi VTuber walau rawan terdoxing"
- **Tombol proyek** "Pixels Town" yang mengarah ke link GitHub Pages-mu
- **Responsif** untuk tampilan mobile dan desktop

Simpan file sebagai `.html` dan buka di browser untuk melihat biodata pixel-art Kayla yang imut! ✨🎨
