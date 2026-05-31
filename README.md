```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Perpisahan Kelas 9K - 9 Kindness</title>
<style>
    body{
        margin:0;
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg,#4facfe,#00f2fe);
        color:#fff;
        text-align:center;
    }

    header{
        padding:60px 20px;
    }

    h1{
        font-size:3rem;
        margin-bottom:10px;
    }

    .container{
        max-width:1000px;
        margin:auto;
        padding:20px;
    }

    .card{
        background:rgba(255,255,255,0.15);
        padding:25px;
        margin:20px 0;
        border-radius:15px;
        backdrop-filter: blur(8px);
    }

    h2{
        color:#ffe082;
    }

    .gallery{
        display:grid;
        grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
        gap:15px;
    }

    .gallery img{
        width:100%;
        border-radius:10px;
    }

    footer{
        padding:20px;
        margin-top:30px;
        background:rgba(0,0,0,0.2);
    }
</style>
</head>
<body>

<header>
    <h1>Perpisahan Kelas 9K</h1>
    <p><b>9 Kindness</b></p>
    <p>Kenangan yang akan selalu tersimpan dalam hati.</p>
</header>

<div class="container">

    <div class="card">
        <h2>✨ Tentang 9 Kindness ✨</h2>
        <p>
            9K (9 Kindness) bukan hanya sebuah kelas,
            tetapi sebuah keluarga yang penuh kebersamaan,
            tawa, perjuangan, dan kenangan indah yang tak terlupakan.
        </p>
    </div>

    <div class="card">
        <h2>📸 Memori-Memori Kelas</h2>
        <div class="gallery">
            <img src="https://files.catbox.moe/qzvt62.jpeg
" alt="Kenangan 1">
            <img src="https://files.catbox.moe/hd75ec.jpeg" alt="Kenangan 2">
            <img src="https://files.catbox.moe/hd75ec.jpeg" alt="Kenangan 3">
            <img src="https://files.catbox.moe/hd75ec.jpeg" alt="Kenangan 4">
        </div>
    </div>

    <div class="card">
        <h2>💌 Ucapan Perpisahan</h2>
        <p>
            Terima kasih untuk semua teman-teman 9K yang telah
            mengisi hari-hari sekolah dengan cerita yang luar biasa.
            Walaupun kita akan melangkah ke jalan yang berbeda,
            semoga persahabatan dan kenangan ini tetap abadi.
        </p>
    </div>

    <div class="card">
        <h2>🌟 Pesan Untuk Kelas 9K</h2>
        <p>
            Jangan pernah melupakan perjalanan yang telah kita lalui bersama.
            Tetaplah menjadi pribadi yang baik, saling menghargai,
            dan terus mengejar cita-cita setinggi mungkin.
            Semoga seluruh keluarga besar 9 Kindness sukses,
            bahagia, dan selalu mengenang masa-masa indah ini.
        </p>
    </div>



        <div class="card">
        <h2>🎥 Video Kenangan 9K - 9 Kindness</h2>

        <video id="videoKenangan" width="80%" controls style="border-radius:10px;">
            <source src="https://files.catbox.moe/l6bzhb.mp4" type="video/mp4">
            Browser Anda tidak mendukung video.
        </video>

        <br><br>

        <button onclick="putarVideo()"
            style="padding:10px 20px; border:none; border-radius:8px; background:#ffca28; cursor:pointer;">
            ▶ Putar Video
        </button>

        <button onclick="pauseVideo()"
            style="padding:10px 20px; border:none; border-radius:8px; background:#ef5350; color:white; cursor:pointer;">
            ⏸ Pause Video
        </button>
    </div>

</div> <!-- penutup container -->

<footer>
    <p>© 2026 9 Kindness - 9K Memories</p>
</footer>

<script>
function putarVideo() {
    document.getElementById("videoKenangan").play();
}

function pauseVideo() {
    document.getElementById("videoKenangan").pause();
}
</script>

</body>
</html>
