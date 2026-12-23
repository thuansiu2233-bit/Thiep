<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Thiệp Giáng Sinh Gửi Người Thương</title>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Quicksand:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
      font-family: 'Quicksand', sans-serif;
      overflow: hidden;
      padding: 20px;
      position: relative;
    }

    /* Hiệu ứng tuyết rơi */
    .snow {
      position: fixed;
      top: -10px;
      color: #fff;
      font-size: 1em;
      user-select: none;
      pointer-events: none;
      animation: fall linear infinite;
      z-index: 1;
    }

    @keyframes fall {
      to {
        transform: translateY(105vh) rotate(360deg);
      }
    }

    /* Khung chứa thiệp */
    .card-container {
      position: relative;
      width: 100%;
      max-width: 440px;
      height: 580px;
      z-index: 2;
      perspective: 1200px;
      cursor: pointer;
    }

    .card {
      position: absolute;
      width: 100%;
      height: 100%;
      border-radius: 20px;
      padding: 36px 28px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      text-align: center;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
      transition: opacity 0.6s ease, transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
      opacity: 0;
      pointer-events: none;
      transform: translateX(40px) scale(0.95);
      border: 3px solid rgba(255, 255, 255, 0.6);
      overflow: hidden;
    }

    .card.active {
      opacity: 1;
      pointer-events: auto;
      transform: translateX(0) scale(1);
    }

    /* Trang trí riêng cho từng tờ */
    .card-1 {
      background: linear-gradient(160deg, #b31217 0%, #e52d27 100%);
      color: #fff8e7;
    }

    .card-2 {
      background: linear-gradient(160deg, #134e5e 0%, #1d7a46 100%);
      color: #f4fff8;
    }

    .card-3 {
      background: linear-gradient(160deg, #1f3b73 0%, #4b6cb7 100%);
      color: #eef4ff;
    }

    .card-4 {
      background: linear-gradient(160deg, #fff6ea 0%, #fde4cf 100%);
      color: #5c2a2a;
      border-color: #d4a373;
    }

    /* Họa tiết góc thiệp */
    .deco-top {
      font-size: 2.8rem;
      line-height: 1;
      filter: drop-shadow(0 4px 6px rgba(0, 0, 0, 0.2));
    }

    .deco-border {
      font-size: 1.2rem;
      letter-spacing: 6px;
      opacity: 0.85;
      margin: 8px 0;
    }

    h1, h2 {
      font-family: 'Dancing Script', cursive;
      font-weight: 700;
      margin-bottom: 12px;
    }

    .card-1 h1 {
      font-size: 2.7rem;
      color: #ffe082;
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
    }

    .card-2 h2 {
      font-size: 2.3rem;
      color: #ffd166;
    }

    .card-3 h2 {
      font-size: 2.3rem;
      color: #ffe5b4;
    }

    .card-4 h2 {
      font-size: 2.2rem;
      color: #b31217;
    }

    .content {
      font-size: 1.05rem;
      line-height: 1.75;
      font-weight: 500;
      padding: 0 6px;
    }

    .content p {
      margin-bottom: 14px;
    }

    .wish-list {
      text-align: left;
      list-style: none;
      padding: 12px 16px;
      background: rgba(255, 255, 255, 0.12);
      border-radius: 14px;
      margin-top: 8px;
    }

    .wish-list li {
      margin-bottom: 10px;
      font-size: 0.98rem;
      line-height: 1.55;
    }

    .wish-list li:last-child {
      margin-bottom: 0;
    }

    .signature {
      margin-top: 14px;
      text-align: right;
      padding-right: 8px;
    }

    .signature span {
      display: block;
      font-size: 0.95rem;
      opacity: 0.85;
    }

    .signature strong {
      font-family: 'Dancing Script', cursive;
      font-size: 1.9rem;
      color: #b31217;
    }

    .footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.88rem;
      opacity: 0.85;
      padding-top: 10px;
      border-top: 1px dashed rgba(255, 255, 255, 0.35);
    }

    .card-4 .footer {
      border-top-color: rgba(179, 18, 23, 0.3);
    }

    /* Thanh điều hướng phía dưới */
    .controls {
      margin-top: 20px;
      display: flex;
      align-items: center;
      gap: 12px;
      z-index: 2;
    }

    .btn {
      background: rgba(255, 255, 255, 0.18);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.4);
      padding: 8px 18px;
      border-radius: 25px;
      font-family: 'Quicksand', sans-serif;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.25s, transform 0.2s;
      backdrop-filter: blur(4px);
    }

    .btn:hover {
      background: rgba(255, 255, 255, 0.3);
      transform: translateY(-1px);
    }

    .dots {
      display: flex;
      gap: 8px;
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.35);
      cursor: pointer;
      transition: transform 0.2s, background 0.2s;
    }

    .dot.active {
      background: #ffd166;
      transform: scale(1.25);
    }
  </style>
</head>
<body>

  <div class="card-container" id="cardContainer" title="Bấm để sang tờ tiếp theo">

    <!-- Tờ 1: Chào người thương -->
    <div class="card card-1 active">
      <div>
        <div class="deco-top">🎄✨🎁</div>
        <div class="deco-border">• ❄️ • ❄️ • ❄️ •</div>
      </div>

      <div>
        <h1>Chào người thương!</h1>
        <div class="content">
          <p>Giáng sinh lại về rồi, ngoài kia đèn hoa rực rỡ và gió đông se lạnh. Anh gửi đến em tấm thiệp nhỏ này từ nơi xa, mang theo tất cả sự ấm áp mà anh có.</p>
          <p>Cảm ơn em vì đã luôn ở đó, làm cho mùa đông năm nay của anh trở nên dịu dàng hơn rất nhiều.</p>
        </div>
      </div>

      <div class="footer">
        <span>Tờ 1 / 4</span>
        <span>Bấm để mở tiếp ➔</span>
      </div>
    </div>

    <!-- Tờ 2: Những câu chúc Giáng sinh -->
    <div class="card card-2">
      <div>
        <div class="deco-top">🎅⭐🔔</div>
        <div class="deco-border">• 🌲 • ✨ • 🌲 •</div>
      </div>

      <div>
        <h2>Chúc Em Giáng Sinh An Lành</h2>
        <ul class="wish-list">
          <li>❄️ Chúc em luôn mạnh khỏe, ngủ ngon mỗi tối và ra đường luôn nhớ mặc thật ấm nhé.</li>
          <li>🎁 Chúc mọi điều bình an, may mắn và dịu dàng nhất sẽ tìm đến với em trong mùa Noel này.</li>
          <li>🌟 Chúc nụ cười rạng rỡ của em luôn tỏa sáng hơn cả ánh đèn trên cây thông kia.</li>
          <li>🎄 Chúc cho mọi ước mơ nhỏ bé của em sớm thành hiện thực.</li>
        </ul>
      </div>

      <div class="footer">
        <span>Tờ 2 / 4</span>
        <span>Bấm để xem tiếp ➔</span>
      </div>
    </div>

    <!-- Tờ 3: Nỗi nhớ và mong muốn đón Giáng sinh cùng nhau -->
    <div class="card card-3">
      <div>
        <div class="deco-top">🦌🌙❄️</div>
        <div class="deco-border">• ☃️ • 💫 • ☃️ •</div>
      </div>

      <div>
        <h2>Nhớ Em Thật Nhiều</h2>
        <div class="content">
          <p>Mỗi lần nhìn thấy các cặp đôi nắm tay nhau đi dưới ánh đèn Giáng sinh, lòng anh lại thấy nhớ em da diết.</p>
          <p>Giá như khoảng cách giữa chúng ta chẳng xa đến thế, để anh có thể chạy đến bên em, nắm lấy đôi bàn tay lạnh của em và cùng em dạo phố, uống một ly cacao nóng.</p>
          <p>Anh mong rằng mùa Giáng sinh tới, và thật nhiều mùa sau nữa, hai đứa mình sẽ được đón Noel cùng nhau thật trọn vẹn.</p>
        </div>
      </div>

      <div class="footer">
        <span>Tờ 3 / 4</span>
        <span>Bấm để đọc lời cuối ➔</span>
      </div>
    </div>

    <!-- Tờ 4: Thấu hiểu sự thiệt thòi & Chữ ký -->
    <div class="card card-4">
      <div>
        <div class="deco-top">🕯️🎀💌</div>
        <div class="deco-border">• ❤️ • ❄️ • ❤️ •</div>
      </div>

      <div>
        <h2>Thương Em Chịu Thiệt Thòi</h2>
        <div class="content">
          <p>Anh biết yêu xa em phải chịu rất nhiều thiệt thòi. Những lúc buồn, lúc mệt hay vào những dịp lễ như hôm nay, em lại phải một mình mạnh mẽ mà không có anh ở cạnh ngay lập tức.</p>
          <p>Cảm ơn em đã bao dung, kiên nhẫn và vẫn chọn đồng hành cùng anh. Anh thương em nhiều lắm, và sẽ luôn cố gắng để sớm rút ngắn khoảng cách này lại, bù đắp cho em thật nhiều.</p>
        </div>
        <div class="signature">
          <span>Thương gửi từ nơi xa,</span>
          <strong>Trần Anh Thuận</strong>
        </div>
      </div>

      <div class="footer">
        <span>Tờ 4 / 4</span>
        <span>Bấm để xem lại ↻</span>
      </div>
    </div>

  </div>

  <!-- Nút điều khiển -->
  <div class="controls">
    <button class="btn" id="prevBtn">← Trước</button>
    <div class="dots" id="dots"></div>
    <button class="btn" id="nextBtn">Tiếp →</button>
  </div>

  <script>
    const cards = document.querySelectorAll('.card');
    const cardContainer = document.getElementById('cardContainer');
    const prevBtn = document.getElementById('prevBtn');
    const nextBtn = document.getElementById('nextBtn');
    const dotsContainer = document.getElementById('dots');
    let currentIndex = 0;

    // Tạo chấm chỉ báo trang
    cards.forEach((_, idx) => {
      const dot = document.createElement('div');
      dot.className = 'dot' + (idx === 0 ? ' active' : '');
      dot.addEventListener('click', (e) => {
        e.stopPropagation();
        showCard(idx);
      });
      dotsContainer.appendChild(dot);
    });

    const dots = document.querySelectorAll('.dot');

    function showCard(index) {
      cards[currentIndex].classList.remove('active');
      dots[currentIndex].classList.remove('active');

      currentIndex = (index + cards.length) % cards.length;

      cards[currentIndex].classList.add('active');
      dots[currentIndex].classList.add('active');
    }

    // Bấm vào thiệp để sang tờ tiếp theo
    cardContainer.addEventListener('click', () => {
      showCard(currentIndex + 1);
    });

    nextBtn.addEventListener('click', () => showCard(currentIndex + 1));
    prevBtn.addEventListener('click', () => showCard(currentIndex - 1));

    // Tạo hiệu ứng tuyết rơi
    function createSnow() {
      const snowflakes = ['❄', '❅', '❆', '•'];
      for (let i = 0; i < 35; i++) {
        const flake = document.createElement('div');
        flake.className = 'snow';
        flake.textContent = snowflakes[Math.floor(Math.random() * snowflakes.length)];
        flake.style.left = Math.random() * 100 + 'vw';
        flake.style.fontSize = (Math.random() * 14 + 8) + 'px';
        flake.style.opacity = Math.random() * 0.7 + 0.3;
        flake.style.animationDuration = (Math.random() * 6 + 5) + 's';
        flake.style.animationDelay = (Math.random() * 5) + 's';
        document.body.appendChild(flake);
      }
    }
    createSnow();
  </script>
</body>
</html>
