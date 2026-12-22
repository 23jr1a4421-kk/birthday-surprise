<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Birthday Nanna ❤️</title>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Playfair+Display:ital,wght@0,600;1,500&family=Poppins:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Poppins', sans-serif;
      min-height: 100vh;
      background: radial-gradient(circle at bottom right, #b3003b, #6b0024 45%, #3d0014 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      overflow-x: hidden;
      color: #fff;
      position: relative;
      padding: 16px;
    }

    /* Floating Hearts */
    .hearts-bg {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .floating-heart {
      position: absolute;
      bottom: -40px;
      animation: floatUp linear infinite;
      user-select: none;
      opacity: 0.85;
    }

    @keyframes floatUp {
      0% { transform: translateY(0) scale(0.8); opacity: 0; }
      20% { opacity: 0.9; }
      80% { opacity: 0.8; }
      100% { transform: translateY(-110vh) scale(1.3); opacity: 0; }
    }

    /* Lock Screen */
    #lock-screen {
      position: relative;
      z-index: 10;
      text-align: center;
      width: 100%;
      max-width: 460px;
      padding: 20px;
    }

    #lock-screen h1 {
      font-family: 'Playfair Display', serif;
      font-size: 2.2rem;
      font-weight: 600;
      color: #fff;
      margin-bottom: 10px;
      text-shadow: 0 2px 12px rgba(255, 77, 109, 0.5);
    }

    #lock-screen p {
      font-size: 1rem;
      color: #f8d7da;
      margin-bottom: 24px;
    }

    .magic-input {
      width: 100%;
      max-width: 300px;
      padding: 13px 20px;
      border-radius: 30px;
      border: 1.5px solid #ffd166;
      background: rgba(60, 0, 20, 0.45);
      color: #fff;
      font-size: 1rem;
      text-align: center;
      outline: none;
      margin-bottom: 20px;
      transition: box-shadow 0.3s ease;
    }

    .magic-input:focus {
      box-shadow: 0 0 15px rgba(255, 209, 102, 0.5);
    }

    .open-btn {
      display: inline-block;
      background: linear-gradient(90deg, #ff3366, #ff6b4a);
      color: #fff;
      border: none;
      padding: 12px 28px;
      border-radius: 30px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 6px 20px rgba(255, 51, 102, 0.45);
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .open-btn:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 25px rgba(255, 51, 102, 0.65);
    }

    #errorMsg {
      color: #ffd166;
      font-size: 0.9rem;
      margin-top: 14px;
      min-height: 20px;
    }

    /* Book Section */
    #book-section {
      display: none;
      position: relative;
      z-index: 10;
      width: 95%;
      max-width: 740px;
      flex-direction: column;
      align-items: center;
      color: #3d0c0c;
    }

    .book-wrapper {
      width: 100%;
      background: linear-gradient(90deg, #5e0014 0%, #8a0020 14px, #fff9f2 14px, #fffaf4 100%);
      border-radius: 10px 22px 22px 10px;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.6), -6px 0 15px rgba(0, 0, 0, 0.35);
      padding: 20px 24px 18px 36px;
      border-right: 10px solid #ecd9ce;
      border-top: 3px solid #d4af37;
      border-bottom: 3px solid #d4af37;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      animation: pageOpen 0.5s ease;
    }

    @keyframes pageOpen {
      from { opacity: 0; transform: scale(0.96); }
      to { opacity: 1; transform: scale(1); }
    }

    .page-header {
      text-align: center;
      border-bottom: 2px dashed rgba(196, 30, 58, 0.35);
      padding-bottom: 8px;
      margin-bottom: 12px;
    }

    .page-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.5rem;
      color: #a40021;
    }

    .page-subtitle {
      font-size: 0.95rem;
      color: #b5384a;
      margin-top: 2px;
    }

    .cover-message {
      text-align: center;
      padding: 24px 18px;
      background: linear-gradient(145deg, #fff0f3, #ffe5ec);
      border: 2px solid #ffb3c1;
      border-radius: 16px;
      margin: 14px 0;
    }

    .cover-message .big-script {
      font-family: 'Dancing Script', cursive;
      font-size: 2.1rem;
      color: #c9184a;
      margin-bottom: 12px;
    }

    .cover-message p {
      font-family: 'Playfair Display', serif;
      font-style: italic;
      font-size: 1.1rem;
      line-height: 1.8;
      color: #590d22;
      margin-bottom: 14px;
    }

    .telugu-line {
      font-weight: 600;
      color: #a4133c;
      font-size: 1.05rem;
    }

    /* NO GAPS + NO FACE CUTTING (Blurred Background + Full Sharp Photo) */
    .photo-frame {
      position: relative;
      width: 100%;
      height: 58vh;
      max-height: 490px;
      min-height: 280px;
      border-radius: 14px;
      overflow: hidden;
      border: 3px solid #f4c2c2;
      box-shadow: 0 10px 25px rgba(164, 0, 33, 0.22);
      margin-bottom: 12px;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #2b000a;
    }

    .photo-blur-bg {
      position: absolute;
      inset: -15px;
      width: calc(100% + 30px);
      height: calc(100% + 30px);
      object-fit: cover;
      filter: blur(18px) brightness(0.65);
      z-index: 0;
    }

    .photo-main {
      position: relative;
      z-index: 1;
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
      display: block;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.35);
    }

    .page-quote {
      font-family: 'Dancing Script', cursive;
      font-size: 1.5rem;
      color: #9e0020;
      text-align: center;
      line-height: 1.35;
      margin: 4px 0;
    }

    .page-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 10px;
      padding-top: 8px;
      border-top: 1px solid rgba(196, 30, 58, 0.25);
      font-size: 0.85rem;
      color: #a4133c;
      font-weight: 600;
    }

    .nav-buttons {
      display: flex;
      gap: 12px;
      margin-top: 14px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .btn-nav {
      background: #fff;
      color: #a40021;
      border: 2px solid #d90429;
      padding: 10px 22px;
      border-radius: 25px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-nav:hover:not(:disabled) {
      background: #d90429;
      color: #fff;
    }

    .btn-nav:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    /* Final Slideshow Modal - NO GAPS + NO FACE CUTTING */
    #slideshow-modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(25, 0, 8, 0.94);
      z-index: 100;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }

    .modal-content {
      width: 95%;
      max-width: 780px;
      background: linear-gradient(145deg, #fff5f7, #ffe3e8);
      border: 4px solid #d4af37;
      border-radius: 20px;
      padding: 20px;
      text-align: center;
      position: relative;
      color: #660012;
      box-shadow: 0 0 40px rgba(255, 77, 109, 0.6);
    }

    .close-btn {
      position: absolute;
      top: 10px;
      right: 18px;
      font-size: 32px;
      color: #a40021;
      cursor: pointer;
      font-weight: bold;
      z-index: 10;
    }

    .modal-content h2 {
      font-family: 'Dancing Script', cursive;
      font-size: 2rem;
      color: #a40021;
      margin-bottom: 10px;
    }

    .slide-frame {
      position: relative;
      width: 100%;
      height: 64vh;
      max-height: 530px;
      min-height: 280px;
      border-radius: 14px;
      overflow: hidden;
      border: 3px solid #ff4d6d;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #2b000a;
    }

    .slide-blur-bg {
      position: absolute;
      inset: -15px;
      width: calc(100% + 30px);
      height: calc(100% + 30px);
      object-fit: cover;
      filter: blur(18px) brightness(0.65);
      z-index: 0;
    }

    .slide-img {
      position: relative;
      z-index: 1;
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
      filter: brightness(1.06);
      transition: opacity 0.4s ease;
      box-shadow: 0 4px 24px rgba(0, 0, 0, 0.4);
    }

    .slide-caption {
      font-family: 'Playfair Display', serif;
      font-style: italic;
      margin-top: 10px;
      font-size: 1.05rem;
    }
  </style>
</head>
<body>

  <div class="hearts-bg" id="heartsBg"></div>

  <!-- Lock Screen -->
  <div id="lock-screen">
    <h1>💗 For You, Nanna 💖</h1>
    <p>Type our magic word to open my heart... 💌</p>
    <input type="password" id="passwordInput" class="magic-input" placeholder="Enter secret code..." />
    <br />
    <button type="button" class="open-btn" id="openHeartBtn">Open My Heart 💝</button>
    <div id="errorMsg"></div>
  </div>

  <!-- Book Section -->
  <div id="book-section">
    <div class="book-wrapper" id="bookPage"></div>

    <div class="nav-buttons">
      <button type="button" class="btn-nav" id="prevBtn">⬅️ Prev Page</button>
      <button type="button" class="btn-nav" id="nextBtn">Next Page ➡️</button>
      <button type="button" class="open-btn" id="slideshowBtn" style="display:none;">
        ✨ Special Slideshow ❤️
      </button>
    </div>
  </div>

  <!-- Final Slideshow Popup -->
  <div id="slideshow-modal">
    <div class="modal-content">
      <span class="close-btn" id="closeSlideBtn">×</span>
      <h2>Happy Birthday Nanna ❤️</h2>
      <div class="slide-frame">
        <img id="slideBlurBg" class="slide-blur-bg" src="" alt="" />
        <img id="slideImage" class="slide-img" src="" alt="Memory" />
      </div>
      <p id="slideCaption" class="slide-caption"></p>
    </div>
  </div>

  <script>
    const SECRET_CODE = "i love you nanna";

    // Exact filenames from your images folder
    const pages = [
      {
        type: "cover",
        title: "TO MY LOVE, MY NANNA ❤️",
        subtitle: "నా ప్రాణమైన నాన్నకు 🌹",
        messageEn: "From the moment you came into my life, every single day became brighter and warmer. You are my favorite person, my safest hug, my peace, and my forever home. No matter what happens, I want to hold your hand through every chapter of life. 💖",
        messageTe: "నాన్న, నువ్వే నా ప్రపంచం... నా చివరి శ్వాస వరకు నిన్నే ప్రేమిస్తూ ఉంటాను! ❤️"
      },
      { type: "photo", img: "k.jpg.jpeg", title: "My Favorite Person ❤️", quote: "Nanna, nee navvu chusthe naa prapancham motham marchipothanu... 💖" },
      { type: "photo", img: "kk.jpg.jpeg", title: "My Safe Place 🤗", quote: "Nee cheyi pattukoni nadiche prathi adugu naaku swargam la anipisthundi! 💕" },
      { type: "photo", img: "photo3.jpeg", title: "Endless Love 🌹", quote: "Ninnu preminchadam naa life lo nenu teesukunna best decision Nanna! ✨" },
      { type: "photo", img: "WhatsApp Image.jpg (2).jpeg", title: "My Heartbeat 💓", quote: "Naa prathi kalalo, naa prathi kshanamlo nuvve untavu... I love you! ❤️" },
      { type: "photo", img: "WhatsApp Image.jpg (3).jpeg", title: "Forever With You 💍", quote: "Enni janmalu ettina, prathi janmalo nuvve naa thoduga kavali Nanna! 💞" },
      { type: "photo", img: "WhatsApp Image.jpg (4).jpeg", title: "My Whole World 🌎", quote: "Nee prema nannu prathi roju inka strong ga, happy ga marchuthundi! 💐" },
      { type: "photo", img: "WhatsApp Image.jpg (5).jpeg", title: "Sweetest Memories 🥰", quote: "Prathi photo lo nee pakkana unna aa kshanam naaku chala precious! ❤️" },
      { type: "photo", img: "WhatsApp Image.jpg.jpeg", title: "Happy Birthday My Love 🎂❤️", quote: "Happy Birthday Nanna! Nuvvu eppudu happy ga undali... Forever & Always Yours! 💖" }
    ];

    let currentPage = 0;
    let slideIndex = 0;
    let slideTimer = null;

    // Floating hearts background
    const heartsBg = document.getElementById("heartsBg");
    const heartSymbols = ["❤️", "💖", "💕", "💗", "🌹"];
    for (let i = 0; i < 22; i++) {
      const h = document.createElement("div");
      h.className = "floating-heart";
      h.innerText = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
      h.style.left = Math.random() * 100 + "vw";
      h.style.fontSize = (14 + Math.random() * 18) + "px";
      h.style.animationDuration = (6 + Math.random() * 7) + "s";
      h.style.animationDelay = (Math.random() * 5) + "s";
      heartsBg.appendChild(h);
    }

    function unlockBook() {
      const inputVal = document.getElementById("passwordInput").value.trim().toLowerCase();
      const errorMsg = document.getElementById("errorMsg");

      if (inputVal === SECRET_CODE) {
        document.getElementById("lock-screen").style.display = "none";
        document.getElementById("book-section").style.display = "flex";
        currentPage = 0;
        renderPage();
      } else {
        errorMsg.innerText = "Wrong magic word! Try: i love you nanna ❤️";
      }
    }

    function renderPage() {
      const bookPage = document.getElementById("bookPage");
      const page = pages[currentPage];

      if (page.type === "cover") {
        bookPage.innerHTML = `
          <div>
            <div class="page-header">
              <div class="page-title">${page.title}</div>
              <div class="page-subtitle">${page.subtitle}</div>
            </div>
            <div class="cover-message">
              <div class="big-script">💌 My Heart to Yours 💌</div>
              <p>${page.messageEn}</p>
              <div class="telugu-line">${page.messageTe}</div>
            </div>
            <div style="text-align:center; font-size:26px; margin-top:14px;">❤️❤️❤️ 🌹 ❤️❤️❤️</div>
          </div>
          <div class="page-footer">
            <span>Cover Page</span>
            <span>Forever Yours 💖</span>
          </div>
        `;
      } else {
        bookPage.innerHTML = `
          <div>
            <div class="page-header">
              <div class="page-title">${page.title}</div>
            </div>
            <div class="photo-frame">
              <img class="photo-blur-bg" src="${page.img}" alt="" />
              <img class="photo-main" src="${page.img}" alt="Memory ${currentPage}" />
            </div>
            <div class="page-quote">${page.quote}</div>
          </div>
          <div class="page-footer">
            <span>Page ${currentPage} of ${pages.length - 1}</span>
            <span>❤️ Love You Always</span>
          </div>
        `;
      }

      document.getElementById("prevBtn").disabled = currentPage === 0;
      document.getElementById("nextBtn").disabled = currentPage === pages.length - 1;
      document.getElementById("slideshowBtn").style.display =
        currentPage === pages.length - 1 ? "inline-block" : "none";
    }

    const photoPages = pages.filter(p => p.type === "photo");

    function openSlideshow() {
      document.getElementById("slideshow-modal").style.display = "flex";
      slideIndex = 0;
      showSlide();
      slideTimer = setInterval(() => {
        slideIndex = (slideIndex + 1) % photoPages.length;
        showSlide();
      }, 2500);
    }

    function showSlide() {
      const img = document.getElementById("slideImage");
      const bg = document.getElementById("slideBlurBg");
      const cap = document.getElementById("slideCaption");
      img.style.opacity = 0;
      setTimeout(() => {
        const src = photoPages[slideIndex].img;
        img.src = src;
        bg.src = src;
        cap.innerText = photoPages[slideIndex].quote;
        img.style.opacity = 1;
      }, 200);
    }

    function closeSlideshow() {
      document.getElementById("slideshow-modal").style.display = "none";
      clearInterval(slideTimer);
    }

    document.getElementById("openHeartBtn").addEventListener("click", unlockBook);
    document.getElementById("passwordInput").addEventListener("keydown", (e) => {
      if (e.key === "Enter") unlockBook();
    });
    document.getElementById("prevBtn").addEventListener("click", () => {
      if (currentPage > 0) {
        currentPage--;
        renderPage();
      }
    });
    document.getElementById("nextBtn").addEventListener("click", () => {
      if (currentPage < pages.length - 1) {
        currentPage++;
        renderPage();
      }
    });
    document.getElementById("slideshowBtn").addEventListener("click", openSlideshow);
    document.getElementById("closeSlideBtn").addEventListener("click", closeSlideshow);
  </script>
</body>
</html>
