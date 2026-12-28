[金門旅遊手冊.html](https://github.com/user-attachments/files/36915134/default.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#174a55">
  <title>金門兩天一夜｜海風聚落小旅行</title>
  <link rel="manifest" href="manifest.json">
  <style>
    :root {
      color-scheme: light;
      --ink: #203d40;
      --teal: #315d61;
      --deep-teal: #24494e;
      --sand: #f4ecdf;
      --mist: #e8f0ed;
      --bud: #b7c8a4;
      --orange: #c97850;
      --paper: #fffdf8;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      background: linear-gradient(180deg, #f8f6ef 0, #fffdf8 390px, #f3f5ef 100%);
      color: var(--ink);
      line-height: 1.75;
      font-family: "Microsoft JhengHei", "PingFang TC", sans-serif;
    }
    .hero {
      position: relative;
      overflow: hidden;
      min-height: 320px;
      padding: 52px 22px 42px;
      color: #fffdf6;
      background:
        radial-gradient(ellipse at 83% 12%, #d9b891 0 8%, transparent 36%),
        radial-gradient(ellipse at 92% 70%, #799994 0 8%, transparent 36%),
        linear-gradient(128deg, #284b50, #527477 65%, #87988a);
    }
    .hero::after {
      position: absolute;
      right: -55px;
      bottom: -100px;
      width: 330px;
      height: 220px;
      border: 1px solid #ffffff35;
      border-radius: 50%;
      box-shadow: 0 0 0 18px #ffffff0b, 0 0 0 38px #ffffff0b, 0 0 0 60px #ffffff0b;
      content: "";
      transform: rotate(-15deg);
    }
    .hero-inner, main { position: relative; width: min(900px, 100%); margin: 0 auto; }
    .eyebrow { color: #f1d8b8; font-size: 13px; letter-spacing: .18em; }
    h1 { margin: 8px 0 4px; font-size: clamp(34px, 8vw, 54px); line-height: 1.2; letter-spacing: .04em; }
    .hero p { margin: 8px 0 0; color: #e7efeb; }
    .quick-facts { display: flex; flex-wrap: wrap; gap: 9px; margin-top: 24px; }
    .quick-facts span { padding: 5px 12px; border: 1px solid #ffffff70; border-radius: 99px; background: #ffffff12; font-size: 14px; }
    nav {
      position: sticky;
      z-index: 2;
      top: 0;
      display: flex;
      justify-content: center;
      overflow-x: auto;
      background: #fffdf8ed;
      border-bottom: 1px solid #e6dfd1;
      box-shadow: 0 4px 14px #203d4010;
      backdrop-filter: blur(12px);
    }
    nav a { flex: 0 0 auto; padding: 12px 18px; color: var(--deep-teal); text-decoration: none; font-size: 14px; font-weight: 700; }
    nav a:hover, nav a:focus-visible { color: #a65335; background: #f5eee2; }
    main { padding: 10px 22px 54px; }
    section { scroll-margin-top: 64px; }
    h2 { margin: 38px 0 16px; color: var(--deep-teal); font-size: 25px; line-height: 1.35; }
    .day-label { color: #b66b49; font-size: 13px; letter-spacing: .16em; }
    .card {
      position: relative;
      margin: 13px 0;
      padding: 18px 20px;
      background: var(--paper);
      border: 1px solid #e9e2d5;
      border-left: 4px solid var(--bud);
      border-radius: 5px 16px 16px 5px;
      box-shadow: 0 8px 24px #203d400b;
    }
    .card h3 { margin: 0; color: #294d50; font-size: 18px; }
    .time { display: inline-block; min-width: 52px; margin-right: 7px; color: #ad6748; font-size: 14px; }
    .card p { margin: 6px 0 8px; color: #536768; }
    .map-link { color: #28666c; font-size: 14px; font-weight: 700; text-decoration-thickness: 1px; text-underline-offset: 3px; }
    .map-link:hover { color: #a65335; }
    .note { margin: 18px 0; padding: 15px 18px; background: linear-gradient(110deg, #f4ecdf, #edf2ea); border: 1px solid #e8e1d3; border-radius: 12px; }
    .note strong { color: #8d563a; }
    .food-list { display: flex; flex-wrap: wrap; gap: 9px; margin: 12px 0; }
    .food-list span { padding: 7px 13px; background: #f1e9dc; border: 1px solid #e7ddcd; border-radius: 99px; color: #52635c; font-size: 14px; }
    label { display: block; padding: 11px 4px; border-bottom: 1px solid #e9e4da; }
    input { width: 19px; height: 19px; margin: 0 10px 0 0; vertical-align: middle; accent-color: var(--teal); }
    .small { color: #677779; font-size: 13px; }
    .gallery-intro { margin: -6px 0 16px; color: #657473; }
    .scenery-gallery { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 18px; }
    .view-card { overflow: hidden; margin: 0; background: #fffdf8; border: 1px solid #e8e1d5; border-radius: 15px; box-shadow: 0 8px 24px #203d400d; }
    .view-card img { display: block; width: 100%; aspect-ratio: 16 / 10; object-fit: cover; background: linear-gradient(135deg, #dfe8df, #e9d8bd); }
    .view-card figcaption { padding: 11px 13px 12px; }
    .view-card figcaption strong { display: block; color: var(--deep-teal); font-size: 16px; }
    .photo-credit { display: block; margin-top: 3px; color: #737e79; font-size: 11px; line-height: 1.5; }
    .photo-credit a { color: #496d69; }
    footer { padding: 24px 18px; background: #e8efeb; color: #526568; text-align: center; font-size: 13px; }
    @media (max-width: 560px) {
      .hero { min-height: 300px; padding: 40px 20px 34px; }
      nav { justify-content: flex-start; }
      nav a { padding: 11px 13px; }
      main { padding-right: 16px; padding-left: 16px; }
      .scenery-gallery { gap: 11px; }
      .view-card { border-radius: 11px; }
      .view-card figcaption { padding: 9px 10px; }
      .view-card figcaption strong { font-size: 14px; }
      .photo-credit { font-size: 10px; }
    }
    @media (max-width: 360px) {
      .scenery-gallery { grid-template-columns: 1fr; }
      .view-card img { aspect-ratio: 16 / 9; }
    }
  </style>
</head>
<body>
  <header class="hero">
    <div class="hero-inner">
      <span class="eyebrow">KINMEN · ISLAND ESCAPE</span>
      <h1>金門兩天一夜</h1>
      <p>慢慢走進閩式聚落，看看戰地故事與海島風景。</p>
      <div class="quick-facts"><span>🗓️ 2 天 1 夜</span><span>🚗 建議租車／包車</span><span>🏠 住宿：金城鎮一帶</span></div>
    </div>
  </header>
  <nav aria-label="頁面導覽">
    <a href="#day1">第一天</a><a href="#day2">第二天</a><a href="#scenery">金門美景</a><a href="#food">吃什麼</a><a href="#pack">行前準備</a>
  </nav>
  <main>
    <section id="day1">
      <h2><span class="day-label">DAY 01</span><br>聚落古厝・金城散步</h2>
      <article class="card">
        <h3><span class="time">上午</span>抵達金門・水頭聚落</h3>
        <p>先到住宿處寄放行李，再漫步水頭聚落，欣賞閩南古厝與洋樓建築。</p>
        <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=金門水頭聚落" target="_blank" rel="noopener noreferrer">在地圖上查看 ↗</a>
      </article>
      <article class="card">
        <h3><span class="time">中午</span>金城鎮午餐</h3>
        <p>回金城鎮找在地小吃，飯後到模範街、總兵署周邊走走。</p>
        <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=金門金城鎮模範街" target="_blank" rel="noopener noreferrer">在地圖上查看 ↗</a>
      </article>
      <article class="card">
        <h3><span class="time">下午</span>翟山坑道</h3>
        <p>走訪花崗岩坑道，認識金門的戰地歷史；入內前確認當日開放資訊。</p>
        <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=金門翟山坑道" target="_blank" rel="noopener noreferrer">在地圖上查看 ↗</a>
      </article>
      <article class="card">
        <h3><span class="time">傍晚</span>莒光樓・金城晚餐</h3>
        <p>登高看金城周邊景色，晚上回市區吃飯、逛街，入住金城鎮。</p>
        <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=金門莒光樓" target="_blank" rel="noopener noreferrer">在地圖上查看 ↗</a>
      </article>
    </section>

    <section id="day2">
      <h2><span class="day-label">DAY 02</span><br>古寧頭・海岸風光</h2>
      <article class="card">
        <h3><span class="time">上午</span>古寧頭戰史館・北山播音牆</h3>
        <p>到古寧頭一帶了解戰役歷史，再看看北山播音牆與周邊聚落。</p>
        <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=金門古寧頭戰史館" target="_blank" rel="noopener noreferrer">在地圖上查看 ↗</a>
      </article>
      <article class="card">
        <h3><span class="time">中午</span>金湖或金城午餐</h3>
        <p>依返程時間選擇就近用餐，預留交通時間前往機場或碼頭。</p>
      </article>
      <article class="card">
        <h3><span class="time">下午</span>慈湖・返程</h3>
        <p>若班次時間充裕，可到慈湖看海與賞鳥；之後提早還車、前往搭機或搭船。</p>
        <a class="map-link" href="https://www.google.com/maps/search/?api=1&query=金門慈湖" target="_blank" rel="noopener noreferrer">在地圖上查看 ↗</a>
      </article>
      <div class="note"><strong>交通小提醒：</strong>景點分散，先確認公車班次；租車請備妥有效駕照並遵守交通規則。行程可依航班／船班時間調整。</div>
    </section>

    <section id="scenery">
      <h2>金門美景圖鑑</h2>
      <p class="gallery-intro">從閩式屋脊到海島夕景，收藏這趟旅程的金門風景。</p>
      <div class="scenery-gallery">
        <figure class="view-card">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/Kinmen_gable.jpg/960px-Kinmen_gable.jpg" alt="金門傳統民居的燕尾屋脊與山牆" loading="lazy">
          <figcaption>
            <strong>閩式聚落・傳統山牆</strong>
            <span class="photo-credit"><a href="https://commons.wikimedia.org/wiki/File:Kinmen_gable.jpg" target="_blank" rel="noopener noreferrer">照片：Rolfmueller</a> · <a href="https://creativecommons.org/licenses/by-sa/3.0/" target="_blank" rel="noopener noreferrer">CC BY-SA 3.0</a></span>
          </figcaption>
        </figure>
        <figure class="view-card">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/93/Juguang_Tower_20180727_%28cropped%29.jpg/960px-Juguang_Tower_20180727_%28cropped%29.jpg" alt="金門莒光樓建築與周邊景色" loading="lazy">
          <figcaption>
            <strong>莒光樓・金城地標</strong>
            <span class="photo-credit"><a href="https://commons.wikimedia.org/wiki/File:Juguang_Tower_20180727_(cropped).jpg" target="_blank" rel="noopener noreferrer">照片：姜明雄</a> · <a href="https://creativecommons.org/publicdomain/zero/1.0/" target="_blank" rel="noopener noreferrer">CC0 1.0</a></span>
          </figcaption>
        </figure>
        <figure class="view-card">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/81/%E5%BB%BA%E5%8A%9F%E5%B6%BC%E5%A4%95%E6%99%AF.jpg/960px-%E5%BB%BA%E5%8A%9F%E5%B6%BC%E5%A4%95%E6%99%AF.jpg" alt="夕陽映照下的金門建功嶼與潮間帶" loading="lazy">
          <figcaption>
            <strong>建功嶼・潮間帶夕色</strong>
            <span class="photo-credit"><a href="https://commons.wikimedia.org/wiki/File:%E5%BB%BA%E5%8A%9F%E5%B6%BC%E5%A4%95%E6%99%AF.jpg" target="_blank" rel="noopener noreferrer">照片：Stephan（賴聖文）</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank" rel="noopener noreferrer">CC BY-SA 4.0</a></span>
          </figcaption>
        </figure>
        <figure class="view-card">
          <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/98/%E9%87%91%E9%96%80%E6%85%B0%E5%BB%AC.jpg/960px-%E9%87%91%E9%96%80%E6%85%B0%E5%BB%AC.jpg" alt="金門古厝慰廬的建築外觀" loading="lazy">
          <figcaption>
            <strong>慰廬・老屋風華</strong>
            <span class="photo-credit"><a href="https://commons.wikimedia.org/wiki/File:%E9%87%91%E9%96%80%E6%85%B0%E5%BB%AC.jpg" target="_blank" rel="noopener noreferrer">照片：Koala0090</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/" target="_blank" rel="noopener noreferrer">CC BY-SA 4.0</a></span>
          </figcaption>
        </figure>
      </div>
    </section>

    <section id="food">
      <h2>金門可以吃什麼</h2>
      <p>找店時可留意這些在地風味，營業時間與公休日出發前再確認：</p>
      <div class="food-list"><span>廣東粥</span><span>牛肉麵</span><span>蚵仔煎</span><span>貢糖</span><span>高粱醋料理</span></div>
    </section>

    <section id="pack">
      <h2>行前準備清單</h2>
      <label><input type="checkbox" id="pack-id">身分證件、機票／船票與住宿資料</label>
      <label><input type="checkbox" id="pack-phone">手機、充電器與行動電源</label>
      <label><input type="checkbox" id="pack-clothes">換洗衣物、防風外套與好走的鞋</label>
      <label><input type="checkbox" id="pack-sun">防曬用品、帽子與水壺</label>
      <label><input type="checkbox" id="pack-meds">個人藥品與簡易雨具</label>
      <p class="small">勾選狀態會保存在這台裝置的瀏覽器中。</p>
    </section>
    <p class="small">本行程為建議路線。景點開放時間、交通班次及航班／船班可能異動，請以出發前官方公告為準；金門風大，留意天候並保留彈性。</p>
  </main>
  <footer>把步調放慢一點，享受金門的海風與老屋。</footer>
  <script>
    for (const box of document.querySelectorAll('input[type="checkbox"]')) {
      box.checked = localStorage.getItem(box.id) === "yes";
      box.addEventListener("change", () => localStorage.setItem(box.id, box.checked ? "yes" : "no"));
    }
  </script>
</body>
</html>
