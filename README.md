<!DOCTYPE html>
<html lang="kk">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Бейсен Құранбек</title>
  <style>
    body {
      font-family: "Segoe UI", Arial, sans-serif;
      background-color: #f5f7fa;
      margin: 0;
      padding: 0;
    }
    header {
      background-color: #2b6cb0;
      color: white;
      text-align: center;
      padding: 20px 0;
    }
    header h1 {
      margin: 0;
      font-size: 28px;
    }
    main {
      max-width: 900px;
      margin: 30px auto;
      background: white;
      border-radius: 10px;
      padding: 25px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    }
    img {
      display: block;
      margin: 0 auto 20px;
      max-width: 260px;
      border-radius: 10px;
    }
    h2 {
      color: #2b6cb0;
    }
    p {
      text-align: justify;
      line-height: 1.6;
      color: #333;
    }

    /* ---- Слайд стилі ---- */
    .slideshow {
      position: relative;
      margin: 40px 0;
      height: 280px;
      overflow: hidden;
      border-radius: 10px;
      box-shadow: 0 4px 16px rgba(0,0,0,0.2);
    }
    .slide {
      position: absolute;
      width: 100%;
      height: 100%;
      opacity: 0;
      transition: opacity 1s ease-in-out;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 22px;
      text-align: center;
      padding: 20px;
    }
    .slide.active {
      opacity: 1;
    }
    .slide:nth-child(1){background: linear-gradient(45deg, #2b6cb0, #90cdf4);}
    .slide:nth-child(2){background: linear-gradient(45deg, #2f855a, #9ae6b4);}
    .slide:nth-child(3){background: linear-gradient(45deg, #b83280, #fbb6ce);}
    .slide:nth-child(4){background: linear-gradient(45deg, #805ad5, #d6bcfa);}
    footer {
      text-align: center;
      padding: 15px;
      background-color: #2b6cb0;
      color: white;
      margin-top: 30px;
      font-size: 14px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Бейсен Құранбек</h1>
    <p>Қазақ журналистикасының жарқын тұлғасы</p>
  </header>

  <main>
    <img src="https://upload.wikimedia.org/wikipedia/kk/6/67/Beisen_Quranbek.jpg" alt="Бейсен Құранбек суреті">

    <h2>Өмірбаяны</h2>
    <p>
      Бейсен Абайұлы Құранбек — қазақ журналистикасының көрнекті өкілі.
      1971 жылы 9 желтоқсанда Алматы облысында дүниеге келген.
      Ол өз өмірін адал еңбек пен халыққа қызмет етуге арнаған тұлға.
    </p>

    <!-- Интерактивті слайдтар -->
    <div class="slideshow">
      <div class="slide active">📺 «Айтуға оңай» бағдарламасының авторы және жүргізушісі</div>
      <div class="slide">🤝 «Қарекет» жобасы арқылы мыңдаған адамға көмек көрсетті</div>
      <div class="slide">🏆 «Құрмет» орденінің иегері, елге үлгі болған азамат</div>
      <div class="slide">💬 Адамгершілік пен әділдікті насихаттаған шынайы журналист</div>
    </div>

    <h2>Мұрасы</h2>
    <p>
      2020 жылы дүниеден өткен Бейсен Құранбек халықтың жүрегінде мәңгі қалды.
      Оның есімімен түрлі шығармашылық байқаулар мен тележобалар ұйымдастырылып келеді.
      Ол ізгілік пен әділдіктің символы болып есте қалды.
    </p>
  </main>

  <footer>
    © 2025 | Айзада жасаған бет | Бейсен Құранбек туралы
  </footer>

  <script>
    // ---- Слайдтардың автоматты ауысуы ----
    let slides = document.querySelectorAll('.slide');
    let current = 0;

    function showNextSlide() {
      slides[current].classList.remove('active');
      current = (current + 1) % slides.length;
      slides[current].classList.add('active');
    }

    setInterval(showNextSlide, 3000); // әр 3 секунд сайын слайд ауысады
  </script>
</body>
</html>
