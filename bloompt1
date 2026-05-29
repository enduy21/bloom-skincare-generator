<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bloom | Skincare Generator Remaja</title>
    
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Glass+Antiqua&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

    <style>
        /* --- CSS STYLING --- */
        * { 
            margin: 0; 
            padding: 0; 
            box-sizing: border-box; 
        }

        body {
            background-color: #F7EDE2; /* Bone White */
            color: #333;
            line-height: 1.6;
            font-family: 'Poppins', sans-serif;
        }

        /* Navigasi Sage Green */
        nav {
            background-color: #84A59D; /* Hijau Sage */
            padding: 10px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed; /* Navigasi tetap (fixed) */
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .brand { 
            display: flex; 
            align-items: center; 
            gap: 12px; 
        }
        
        .brand img { 
            width: 45px; 
            height: 45px; 
            object-fit: cover; 
            border-radius: 50%; 
            border: 2px solid white; 
        }
        
        .brand span { 
            color: white; 
            font-size: 1.8rem; 
            font-family: 'Glass Antiqua', cursive;
        }

        nav ul { 
            list-style: none; 
            display: flex; 
        }
        
        nav ul li { 
            margin-left: 20px; 
        }
        
        nav ul li a { 
            color: white; 
            text-decoration: none; 
        }

        /* Banner Atas (Peach) */
        header {
            height: 55vh;
            background-color: #F5CAC3; /* Peach */
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 0 20px;
            margin-top: 65px;
        }

        .hero-content h1 { 
            font-size: 2.8rem; 
            color: #444; 
            font-weight: 600;
            margin-bottom: 10px;
        }
        
        .hero-content p {
            font-size: 1.1rem;
            color: #555;
        }

        /* Skincare Generator Section */
        .generator-section { 
            padding: 80px 5%; 
            text-align: center; 
        }
        
        .generator-section h2 { 
            color: #84A59D; 
            margin-bottom: 40px; 
            font-size: 2rem; 
        }

        /* Grid Gambar Masalah Kulit */
        .image-button-group {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 40px;
        }

        .card-option { 
            width: 180px; 
            cursor: pointer; 
        }
        
        .card-option input { 
            display: none; 
        } 

        .card-content {
            background: white;
            border: 3px solid transparent;
            border-radius: 15px;
            overflow: hidden;
            padding-bottom: 15px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
        }

        .card-content img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            display: block;
        }

        .card-content p { 
            margin-top: 12px; 
            font-weight: 600; 
            font-size: 0.9rem; 
            color: #555; 
        }

        /* Efek Interaktif (Warna Jingga saat diklik) */
        .card-option input:checked + .card-content {
            border-color: #F6BD60; /* Jingga */
            transform: translateY(-10px);
            box-shadow: 0 8px 20px rgba(246, 189, 96, 0.3);
        }

        .card-option input:checked + .card-content p { 
            color: #F6BD60; 
        }

        /* Tombol Dapatkan Rekomendasi */
        .btn-submit {
            background-color: #84A59D;
            color: white;
            border: none;
            padding: 15px 45px;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            font-family: 'Poppins', sans-serif;
            transition: 0.3s;
        }
        
        .btn-submit:hover {
            background-color: #6c8a82;
        }

        /* --- STYLING POP-UP MODAL (BARU) --- */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 2000;
            visibility: hidden; /* Sembunyi secara default */
            opacity: 0;
            transition: 0.3s ease;
        }

        /* Menampilkan modal */
        .modal-overlay.active {
            visibility: visible;
            opacity: 1;
        }

        .modal-box {
            background: white;
            padding: 35px;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            text-align: left;
            box-shadow: 0 10px 25px rgba(0,0,0,0.2);
            border: 3px solid #F5CAC3; /* Aksen Peach */
            transform: scale(0.8);
            transition: 0.3s ease;
        }

        .modal-overlay.active .modal-box {
            transform: scale(1);
        }

        .modal-box h3 {
            color: #84A59D; /* Sage Green */
            margin-bottom: 15px;
            font-size: 1.5rem;
            text-align: center;
        }

        .skincare-result {
            background-color: #FFF9F0;
            padding: 15px;
            border-left: 5px solid #F6BD60; /* Aksen Jingga */
            border-radius: 5px;
            margin-top: 15px;
        }

        .btn-close {
            display: block;
            margin: 25px auto 0;
            background-color: #84A59D;
            color: white;
            border: none;
            padding: 10px 30px;
            border-radius: 20px;
            cursor: pointer;
            font-weight: 600;
        }

        footer { 
            background-color: #333; 
            color: white; 
            text-align: center; 
            padding: 30px; 
            margin-top: 50px; 
        }
    </style>
</head>
<body>

    <nav>
    <div class="brand">
        <img src="Bloom.png" alt="Logo Bloom"> 
        <span>Bloom</span>
    </div>
    <ul>
        <li><a href="#">Beranda</a></li>
        <li><a href="#generator">Generator</a></li>
    </ul>
</nav>

    <header>
        <div class="hero-content">
            <h1>Embracing Every Phase <br>of Your Skin.</h1>
            <p>Pilih keluhan kulitmu di bawah ini untuk melihat rekomendasi perawatan wajah yang aman!</p>
        </div>
    </header>

    <section id="generator" class="generator-section">
        <h2>Pilih Masalah Kulitmu</h2>
        
        <div class="image-button-group">
            
            <label class="card-option">
                <input type="checkbox" name="skin" value="jerawat">
                <div class="card-content">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQSLfVTGRHcwS77DFzg7XFk1QRzst0_nDttNw&s" alt="Jerawat"> <p>Jerawat</p>
                </div>
            </label>

            <label class="card-option">
                <input type="checkbox" name="skin" value="berminyak">
                <div class="card-content">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSVJnNzAHnwgwe2KPuXPF7djRLTOR1_WH83Mg&s" alt="Berminyak">
                    <p>Kulit Berminyak</p>
                </div>
            </label>

            <label class="card-option">
                <input type="checkbox" name="skin" value="kusam">
                <div class="card-content">
                    <img src="https://asset.kompas.com/crops/WyFHbONR1JdmSnpMutlKgj3YIQM=/0x0:1000x667/750x500/data/photo/2020/06/03/5ed72e51ac311.jpg" alt="Kusam">
                    <p>Kulit Kusam</p>
                </div>
            </label>

            <label class="card-option">
                <input type="checkbox" name="skin" value="pori">
                <div class="card-content">
                    <img src="https://d1vbn70lmn1nqe.cloudfront.net/prod/wp-content/uploads/2023/09/27062322/Komedo-Jenis-Penyebab-dan-Pengobatan-yang-Perlu-Diketahui-.jpg.webp" alt="Pori & Komedo">
                    <p>Komedo & Pori</p>
                </div>
            </label>

            <label class="card-option">
                <input type="checkbox" name="skin" value="kering">
                <div class="card-content">
                    <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRtysnQ4HsL7mY1xAY6hEA9Eq_G65XixDsvMA&s" alt="Kering">
                    <p>Kulit Kering</p>
                </div>
            </label>

        </div>

        <button type="button" class="btn-submit" onclick="tampilkanRekomendasi()">Dapatkan Rekomendasi</button>
    </section>

    <div class="modal-overlay" id="skincareModal">
        <div class="modal-box">
            <h3>Rekomendasi Skincare Bloom</h3>
            <div id="modalText"></div>
            <button class="btn-close" onclick="tutupModal()">Tutup</button>
        </div>
    </div>

    <footer>
        <p>© 2026 Bloom Project - Stephanie Enda A.S.</p>
    </footer>

    <script>
        function tampilkanRekomendasi() {
            const pilihan = document.querySelectorAll('input[name="skin"]:checked');
            
            if (pilihan.length === 0) {
                alert("Silakan pilih minimal satu masalah kulit terlebih dahulu!");
                return;
            }

            const masalahKulit = pilihan[0].value;
            let teksHasil = "";

            
            if (masalahKulit === "jerawat") {
                teksHasil = `
                    <p>Halo! Untuk kulit <strong>Berjerawat</strong>, berikut tahapan dasarnya:</p>
                    <div class="skincare-result">
                        1. <strong>Cleanser:</strong> Gunakan sabun muka lembut dengan kandungan Salicylic Acid.<br>
                        2. <strong>Moisturizer:</strong> Pelembap gel ringan (Non-Comedogenic).<br>
                        3. <strong>Sunscreen:</strong> Physical sunscreen bertekstur cair (matte finish).
                    </div>`;
            } else if (masalahKulit === "berminyak") {
                teksHasil = `
                    <p>Halo! Untuk tipe kulit <strong>Berminyak</strong>, yuk coba langkah ini:</p>
                    <div class="skincare-result">
                        1. <strong>Cleanser:</strong> Gel cleanser yang mengontrol minyak berlebih.<br>
                        2. <strong>Moisturizer:</strong> Pelembap berbahan dasar air (oil-free).<br>
                        3. <strong>Sunscreen:</strong> Gunakan Sunscreen tipe Gel atau Matte.
                    </div>`;
            } else if (masalahKulit === "kusam") {
                teksHasil = `
                    <p>Halo! Biar kulit <strong>Kusam</strong> kamu kembali cerah dan glowing:</p>
                    <div class="skincare-result">
                        1. <strong>Cleanser:</strong> Pembersih wajah yang mencerahkan.<br>
                        2. <strong>Moisturizer:</strong> Pelembap dengan kandungan Niacinamide ringan.<br>
                        3. <strong>Sunscreen:</strong> Wajib digunakan setiap pagi agar kulit terlindung dari sinar UV.
                    </div>`;
            } else if (masalahKulit === "pori") {
                teksHasil = `
                    <p>Halo! Menangani keluhan <strong>Komedo & Pori-Pori</strong> besar:</p>
                    <div class="skincare-result">
                        1. <strong>Cleanser:</strong> Deep cleansing foam yang membersihkan pori secara mendalam.<br>
                        2. <strong>Moisturizer:</strong> Pelembap ringan yang menjaga kelembapan kulit tanpa menyumbat.<br>
                        3. <strong>Exfoliating (1-2x seminggu):</strong> Gunakan produk BHA lembut khusus remaja.
                    </div>`;
            } else if (masalahKulit === "kering") {
                teksHasil = `
                    <p>Halo! Hidrasi kulit <strong>Kering</strong> kamu dengan langkah berikut:</p>
                    <div class="skincare-result">
                        1. <strong>Cleanser:</strong> Gentle milk/cream cleanser yang tidak membuat kulit terasa ketarik.<br>
                        2. <strong>Moisturizer:</strong> Krim pelembap yang mengandung Ceramide atau Hyaluronic Acid.<br>
                        3. <strong>Sunscreen:</strong> Sunscreen dengan efek melembapkan (dewy/creamy).
                    </div>`;
            }

            // Memasukkan teks ke modal dan memunculkannya
            document.getElementById("modalText").innerHTML = teksHasil;
            document.getElementById("skincareModal").classList.add("active");
        }

        function tutupModal() {
            document.getElementById("skincareModal").classList.remove("active");
        }
    </script>

</body>
</html>
