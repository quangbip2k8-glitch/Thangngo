<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Thắng Ngơ - Huyền Thoại Bất Tử 🤪</title>
<style>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', 'Comic Sans MS', cursive, sans-serif;
  }

  body {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(-45deg, #ff9a9e, #fad0c4, #fbc2eb, #a6c1ee);
    background-size: 400% 400%;
    animation: gradientBG 10s ease infinite;
    overflow: hidden;
    position: relative;
    padding: 20px;
  }

  @keyframes gradientBG {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }

  /* Bong bóng emoji bay lên */
  .emoji {
    position: absolute;
    font-size: 30px;
    animation: floatUp 12s linear infinite;
    opacity: 0.7;
  }
  .emoji:nth-child(1) { left: 5%;  animation-delay: 0s;   font-size: 40px; }
  .emoji:nth-child(2) { left: 20%; animation-delay: 2s;   font-size: 28px; }
  .emoji:nth-child(3) { left: 40%; animation-delay: 4s;   font-size: 36px; }
  .emoji:nth-child(4) { left: 60%; animation-delay: 1s;   font-size: 32px; }
  .emoji:nth-child(5) { left: 75%; animation-delay: 3s;   font-size: 44px; }
  .emoji:nth-child(6) { left: 90%; animation-delay: 5s;   font-size: 26px; }

  @keyframes floatUp {
    0%   { transform: translateY(100vh) rotate(0deg); opacity: 0; }
    10%  { opacity: 0.8; }
    90%  { opacity: 0.8; }
    100% { transform: translateY(-100px) rotate(360deg); opacity: 0; }
  }

  .card {
    position: relative;
    width: 100%;
    max-width: 420px;
    padding: 35px 28px;
    border-radius: 28px;
    background: rgba(255, 255, 255, 0.55);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 2px solid rgba(255, 255, 255, 0.8);
    box-shadow: 0 25px 60px rgba(0, 0, 0, 0.15),
                inset 0 2px 0 rgba(255, 255, 255, 0.9);
    text-align: center;
    animation: fadeUp 1s ease forwards;
    opacity: 0;
    transform: translateY(40px);
  }

  @keyframes fadeUp {
    to { opacity: 1; transform: translateY(0); }
  }

  .avatar-wrap {
    width: 150px;
    height: 150px;
    margin: 0 auto 18px;
    position: relative;
  }

  .avatar {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: linear-gradient(135deg, #ffd700, #ff6b9d, #a855f7, #4facfe);
    padding: 5px;
    animation: spinGlow 6s linear infinite;
  }

  .avatar img {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    object-fit: cover;
    border: 4px solid #fff;
    display: block;
  }

  @keyframes spinGlow {
    0%   { box-shadow: 0 0 20px rgba(255, 215, 0, 0.6); }
    25%  { box-shadow: 0 0 25px rgba(255, 107, 157, 0.7); }
    50%  { box-shadow: 0 0 25px rgba(168, 85, 247, 0.7); }
    75%  { box-shadow: 0 0 25px rgba(79, 172, 254, 0.7); }
    100% { box-shadow: 0 0 20px rgba(255, 215, 0, 0.6); }
  }

  /* Cái vương miện "ngơ" */
  .crown {
    position: absolute;
    top: -22px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 40px;
    animation: bounce 1.5s ease-in-out infinite;
    filter: drop-shadow(0 4px 8px rgba(0,0,0,0.3));
  }

  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50%      { transform: translateX(-50%) translateY(-8px); }
  }

  h1 {
    font-size: 30px;
    font-weight: 900;
    margin-bottom: 6px;
    background: linear-gradient(90deg, #ff6b9d, #a855f7, #4facfe);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    letter-spacing: 1px;
  }

  .tagline {
    font-size: 14px;
    color: #6b4c9a;
    margin-bottom: 22px;
    font-weight: 600;
    letter-spacing: 0.5px;
  }

  .desc-box {
    background: rgba(255, 255, 255, 0.75);
    border-radius: 16px;
    padding: 16px 18px;
    margin-bottom: 20px;
    border: 1px dashed #a855f7;
    text-align: left;
  }

  .desc-box p {
    font-size: 14px;
    color: #4a3a6b;
    line-height: 1.7;
  }

  .desc-box p strong {
    color: #a855f7;
  }

  .fun-facts {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-bottom: 22px;
  }

  .fact {
    background: linear-gradient(135deg, rgba(255,255,255,0.85), rgba(255,255,255,0.55));
    border-radius: 14px;
    padding: 12px 8px;
    border: 1px solid rgba(168, 85, 247, 0.3);
    transition: all 0.3s ease;
  }

  .fact:hover {
    transform: translateY(-4px) scale(1.03);
    box-shadow: 0 10px 20px rgba(168, 85, 247, 0.25);
  }

  .fact .icon {
    font-size: 24px;
    display: block;
    margin-bottom: 4px;
  }

  .fact .text {
    font-size: 11px;
    font-weight: 700;
    color: #6b4c9a;
    line-height: 1.3;
  }

  .btn {
    display: inline-block;
    padding: 15px 42px;
    border-radius: 50px;
    border: none;
    background: linear-gradient(90deg, #ff6b9d, #a855f7, #4facfe);
    background-size: 200% 100%;
    color: white;
    font-size: 16px;
    font-weight: 800;
    letter-spacing: 1px;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 12px 30px rgba(168, 85, 247, 0.4);
    animation: btnShine 3s linear infinite;
  }

  @keyframes btnShine {
    0%   { background-position: 0% 50%; }
    100% { background-position: 200% 50%; }
  }

  .btn:hover {
    transform: translateY(-3px) scale(1.05);
    box-shadow: 0 18px 45px rgba(255, 107, 157, 0.6);
  }

  .btn:active {
    transform: translateY(0) scale(0.98);
  }

  .footer-note {
    margin-top: 18px;
    font-size: 11px;
    color: #6b4c9a;
    font-style: italic;
    opacity: 0.85;
  }

  /* Hiệu ứng rung khi bấm nút */
  .shake {
    animation: shake 0.6s;
  }

  @keyframes shake {
    0%, 100% { transform: translateX(0); }
    15% { transform: translateX(-8px) rotate(-3deg); }
    30% { transform: translateX(8px) rotate(3deg); }
    45% { transform: translateX(-8px) rotate(-3deg); }
    60% { transform: translateX(8px) rotate(3deg); }
    75% { transform: translateX(-4px); }
  }
</style>
</head>
<body>

  <span class="emoji">🤪</span>
  <span class="emoji">😂</span>
  <span class="emoji">🌟</span>
  <span class="emoji">🍀</span>
  <span class="emoji">🎉</span>
  <span class="emoji">💫</span>

  <div class="card" id="card">
    <div class="avatar-wrap">
      <div class="crown">👑</div>
      <div class="avatar">
        <img src="https://api.dicebear.com/7.x/fun-emoji/svg?seed=ThangNgo" alt="Thắng Ngơ">
      </div>
    </div>

    <h1>THẮNG NGƠ</h1>
    <p class="tagline">✨ Huyền Thoại Sống Mãi Trong Tim Fan ✨</p>

    <div class="desc-box">
      <p>
        <strong>Thắng Ngơ</strong> — không phải ngơ ngác, mà là
        <strong>ngơ ngơ dễ thương</strong> 😍. Người ta nói "trời sinh voi sinh cỏ",
        còn Thắng thì trời sinh ra để làm
        <strong>cả hội bạn cười mỗi ngày</strong>. 🤣
      </p>
    </div>

    <div class="fun-facts">
      <div class="fact">
        <span class="icon">🤪</span>
        <span class="text">Độ ngơ<br><b style="color:#a855f7;font-size:13px;">10/10</b></span>
      </div>
      <div class="fact">
        <span class="icon">💖</span>
        <span class="text">Độ dễ thương<br><b style="color:#a855f7;font-size:13px;">Vô địch</b></span>
      </div>
      <div class="fact">
        <span class="icon">😂</span>
        <span class="text">Khả năng<br><b style="color:#a855f7;font-size:13px;">Gây cười</b></span>
      </div>
      <div class="fact">
        <span class="icon">🏆</span>
        <span class="text">Danh hiệu<br><b style="color:#a855f7;font-size:13px;">Ngơ No.1</b></span>
      </div>
    </div>

    <button class="btn" onclick="showSecret()">👉 BẤM XEM BÍ MẬT 👈</button>

    <p class="footer-note">
      ⚠️ Trang này được tạo bởi hội bạn thân — thề là chỉ để cười, không có ý gì xấu đâu nha 😘
    </p>
  </div>

<script>
  const secrets = [
    "💌 Thắng Ngơ là đứa bạn mà ai cũng muốn có!",
    "🤣 90% câu chuyện cười của hội là nhờ Thắng mà có!",
    "🌟 Nếu Thắng ngơ mà bị gọi là ngơ, thì ngơ ở đây = đáng yêu!",
    "🎁 Thắng Ngơ chính thức là 'Bảo vật quốc gia' của lớp!",
    "🍀 Thắng Ngơ - người mang lại tiếng cười mỗi ngày!",
    "😎 Nói nhỏ: Thắng Ngơ còn đẹp trai ngầm nữa đó nha!",
    "🚀 Thắng Ngơ mà 'nghiêm túc' thì cả hội sợ xanh mặt!",
    "❤️ Thắng Ngơ - mãi là đứa bạn quốc dân!"
  ];

  let clickCount = 0;

  function showSecret() {
    const card = document.getElementById('card');
    card.classList.add('shake');
    setTimeout(() => card.classList.remove('shake'), 600);

    // Pháo giấy emoji
    for (let i = 0; i < 8; i++) {
      createConfetti();
    }

    const msg = secrets[clickCount % secrets.length];
    clickCount++;

    setTimeout(() => {
      alert(msg + "\n\n(Đã bấm " + clickCount + " lần 😄)");
    }, 300);
  }

  function createConfetti() {
    const emojis = ['🎉', '✨', '🌟', '💖', '😂', '🤪', '🎊', '⭐'];
    const el = document.createElement('div');
    el.textContent = emojis[Math.floor(Math.random() * emojis.length)];
    el.style.position = 'fixed';
    el.style.left = Math.random() * 100 + 'vw';
    el.style.top = '100vh';
    el.style.fontSize = (18 + Math.random() * 20) + 'px';
    el.style.zIndex = '9999';
    el.style.pointerEvents = 'none';
    el.style.transition = 'all ' + (1.5 + Math.random()) + 's ease-out';
    document.body.appendChild(el);

    setTimeout(() => {
      el.style.top = '-50px';
      el.style.transform = 'rotate(' + (Math.random() * 720 - 360) + 'deg)';
      el.style.opacity = '0';
    }, 50);

    setTimeout(() => el.remove(), 3000);
  }
</script>

</body>
</html>
