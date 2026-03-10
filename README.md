<audio id="loveMusic" autoplay loop>
  <source src="https://www.albumaty.com/dl/120617/Amr-Diab-Ma3ak-Alby.mp3" type="audio/mpeg">
</audio>

<script>
document.addEventListener("click", function () {
  const music = document.getElementById("loveMusic");
  music.play();
});
</script>...
</script>

<audio id="loveMusic" autoplay loop>
  <source src="https://www.albumaty.com/dl/120617/Amr-Diab-Ma3ak-Alby.mp3" type="audio/mpeg">
</audio>

<script>
document.addEventListener("click", function () {
  const music = document.getElementById("loveMusic");
  music.play();
});
</script>

</body>
</html>...
</script>

<audio id="loveMusic" autoplay loop>
  <source src="https://www.albumaty.com/dl/120617/Amr-Diab-Ma3ak-Alby.mp3" type="audio/mpeg">
</audio>

<script>
document.addEventListener("click", function () {
  const music = document.getElementById("loveMusic");
  music.play();
});
</script>

</body>
</html>
<!doctype html>
<html lang="ar" dir="rtl" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Our Little Love Story</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&amp;family=Cormorant+Garamond:wght@300;400;600&amp;display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    
    html, body {
      height: 100%;
      width: 100%;
      overflow-x: hidden;
    }
    
    .app-wrapper {
      min-height: 100%;
      width: 100%;
      position: relative;
    }
    

    
    .font-arabic {
      font-family: 'Amiri', serif;
    }
    
    .font-elegant {
      font-family: 'Cormorant Garamond', serif;
    }
    
    @keyframes float {
      0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.7; }
      50% { transform: translateY(-20px) rotate(5deg); opacity: 1; }
    }
    
    @keyframes pulse-glow {
      0%, 100% { opacity: 0.4; transform: scale(1); }
      50% { opacity: 0.8; transform: scale(1.1); }
    }
    
    @keyframes drift {
      0% { transform: translateY(100%) rotate(0deg); opacity: 0; }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% { transform: translateY(-100%) rotate(360deg); opacity: 0; }
    }
    
    @keyframes shimmer {
      0% { background-position: -200% center; }
      100% { background-position: 200% center; }
    }
    
    @keyframes fade-in-up {
      from { opacity: 0; transform: translateY(30px); }
      to { opacity: 1; transform: translateY(0); }
    }
    
    @keyframes fade-in-slow {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    
    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      14% { transform: scale(1.1); }
      28% { transform: scale(1); }
      42% { transform: scale(1.1); }
      70% { transform: scale(1); }
    }
    
    @keyframes scale-in {
      from { transform: scale(0.8); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }
    
    @keyframes slide-up {
      from { transform: translateY(50px); opacity: 0; }
      to { transform: translateY(0); opacity: 1; }
    }
    
    @keyframes float-notification {
      0% { transform: translateY(100px) scale(0.8); opacity: 0; }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% { transform: translateY(-100px) scale(1); opacity: 0; }
    }
    
    @keyframes heart-burst {
      0% { transform: scale(1) rotate(0deg); opacity: 1; }
      100% { transform: scale(0) rotate(360deg); opacity: 0; }
    }
    
    .floating-notification {
      position: fixed;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      z-index: 9999;
      pointer-events: none;
    }
    
    .notification-box {
      background: linear-gradient(135deg, rgba(232,180,184,0.95) 0%, rgba(212,175,55,0.9) 100%);
      border: 2px solid rgba(255,255,255,0.3);
      border-radius: 2rem;
      padding: 2rem 3rem;
      text-align: center;
      backdrop-filter: blur(20px);
      box-shadow: 0 30px 80px rgba(232,180,184,0.4), 0 0 60px rgba(212,175,55,0.3);
      animation: float-notification 4s ease-in-out forwards;
    }
    
    .notification-text {
      font-family: 'Amiri', serif;
      font-size: 1.8rem;
      color: #fff;
      text-shadow: 0 2px 10px rgba(0,0,0,0.2);
      margin: 0;
      font-weight: bold;
      letter-spacing: 0.1em;
    }
    
    .notification-emoji {
      font-size: 2.5rem;
      margin-bottom: 0.5rem;
      display: inline-block;
      animation: heartbeat 0.6s ease-in-out infinite;
    }
    
    .heart-burst-particle {
      position: absolute;
      font-size: 2rem;
      pointer-events: none;
    }
    
    .animate-float {
      animation: float 6s ease-in-out infinite;
    }
    
    .animate-pulse-glow {
      animation: pulse-glow 4s ease-in-out infinite;
    }
    
    .animate-drift {
      animation: drift 15s linear infinite;
    }
    
    .animate-shimmer {
      background: linear-gradient(90deg, transparent, rgba(212,175,55,0.3), transparent);
      background-size: 200% 100%;
      animation: shimmer 3s ease-in-out infinite;
    }
    
    .animate-fade-in-up {
      animation: fade-in-up 1s ease-out forwards;
    }
    
    .animate-fade-in-slow {
      animation: fade-in-slow 2s ease-out forwards;
    }
    
    .animate-heartbeat {
      animation: heartbeat 2s ease-in-out infinite;
    }
    
    .animate-scale-in {
      animation: scale-in 0.8s ease-out forwards;
    }
    
    .animate-slide-up {
      animation: slide-up 0.8s ease-out forwards;
    }
    
    .page-transition {
      transition: opacity 1.5s ease-in-out, transform 1.5s ease-in-out;
    }
    
    .page-hidden {
      opacity: 0;
      transform: scale(0.95);
      pointer-events: none;
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
    }
    
    .page-visible {
      opacity: 1;
      transform: scale(1);
      pointer-events: auto;
      position: relative;
    }
    
    .glow-orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(60px);
      pointer-events: none;
    }
    
    .heart-particle {
      position: absolute;
      pointer-events: none;
      font-size: 1.5rem;
    }
    
    .rose-petal {
      position: absolute;
      width: 20px;
      height: 25px;
      background: linear-gradient(135deg, #e8b4b8 0%, #d4919a 50%, #c27882 100%);
      border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
      opacity: 0.6;
      pointer-events: none;
    }
    
    .input-romantic {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(212,175,55,0.3);
      backdrop-filter: blur(10px);
      transition: all 0.4s ease;
    }
    
    .input-romantic:focus {
      border-color: rgba(212,175,55,0.8);
      box-shadow: 0 0 30px rgba(212,175,55,0.2);
      outline: none;
    }
    
    .btn-romantic {
      background: linear-gradient(135deg, rgba(212,175,55,0.2) 0%, rgba(212,175,55,0.4) 100%);
      border: 1px solid rgba(212,175,55,0.5);
      transition: all 0.4s ease;
      cursor: pointer;
    }
    
    .btn-romantic:hover {
      background: linear-gradient(135deg, rgba(212,175,55,0.4) 0%, rgba(212,175,55,0.6) 100%);
      transform: translateY(-2px);
      box-shadow: 0 10px 40px rgba(212,175,55,0.3);
    }
    
    .btn-romantic:active {
      transform: translateY(0);
    }
    
    .poem-line {
      opacity: 0;
      animation: fade-in-up 0.8s ease-out forwards;
    }
    
    .poem-line-2 {
      opacity: 0;
      transform: translateY(20px);
    }
    
    .error-shake {
      animation: shake 0.5s ease-in-out;
    }
    
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-10px); }
      40% { transform: translateX(10px); }
      60% { transform: translateX(-10px); }
      80% { transform: translateX(10px); }
    }
    
    .nav-buttons {
      display: flex;
      gap: 1rem;
      justify-content: center;
      padding: 1.5rem;
      flex-wrap: wrap;
    }
    
    .nav-btn {
      padding: 0.6rem 1.2rem;
      border-radius: 2rem;
      font-size: 0.875rem;
      border: 1px solid rgba(212,175,55,0.3);
      color: rgba(212,175,55,0.7);
      background: rgba(212,175,55,0.05);
      cursor: pointer;
      transition: all 0.3s ease;
      font-family: 'Cormorant Garamond', serif;
      text-decoration: none;
      display: inline-block;
    }
    
    .nav-btn:hover {
      border-color: rgba(212,175,55,0.8);
      color: rgba(212,175,55,1);
      background: rgba(212,175,55,0.15);
    }
    
    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1.5rem;
      padding: 2rem;
    }
    
    .gallery-item {
      aspect-ratio: 1;
      background: linear-gradient(135deg, rgba(232,180,184,0.2), rgba(212,175,55,0.1));
      border: 1px solid rgba(212,175,55,0.2);
      border-radius: 1rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 3rem;
      opacity: 0;
      animation: scale-in 0.6s ease-out forwards;
    }
    
    .gallery-item:nth-child(1) { animation-delay: 0.1s; }
    .gallery-item:nth-child(2) { animation-delay: 0.2s; }
    .gallery-item:nth-child(3) { animation-delay: 0.3s; }
    .gallery-item:nth-child(4) { animation-delay: 0.4s; }
    .gallery-item:nth-child(5) { animation-delay: 0.5s; }
    .gallery-item:nth-child(6) { animation-delay: 0.6s; }
    
    .counter {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      margin: 2rem 0;
    }
    
    .counter-item {
      text-align: center;
      padding: 1rem 1.5rem;
      background: rgba(212,175,55,0.1);
      border: 1px solid rgba(212,175,55,0.2);
      border-radius: 0.5rem;
      opacity: 0;
      animation: fade-in-up 0.8s ease-out forwards;
    }
    
    .counter-value {
      font-size: 2.5rem;
      font-weight: bold;
      color: #d4af37;
      font-family: 'Cormorant Garamond', serif;
      line-height: 1;
    }
    
    .counter-label {
      font-size: 0.75rem;
      color: rgba(212,175,55,0.7);
      text-transform: uppercase;
      margin-top: 0.25rem;
      font-family: 'Cormorant Garamond', serif;
      letter-spacing: 0.1em;
    }
    
    .login-mode {
      display: none !important;
    }
    
    .login-mode.active-login {
      display: block !important;
    }


  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js" type="text/javascript"></script>
 </head>
 <body class="h-full w-full overflow-auto">
  <div class="app-wrapper" id="app-container">
   <!-- Floating Timer Removed --> <!-- Admin Panel -->
   <div id="admin-panel" style="
     display: none;
     position: fixed;
     top: 130px;
     right: 20px;
     width: 320px;
     max-height: 450px;
     background: linear-gradient(135deg, rgba(26,26,46,0.98) 0%, rgba(45,31,47,0.95) 100%);
     border: 1px solid rgba(212,175,55,0.25);
     border-radius: 0.75rem;
     padding: 1.2rem;
     z-index: 10000;
     box-shadow: 0 15px 50px rgba(0,0,0,0.6);
     font-family: 'Amiri', serif;
     overflow-y: auto;
     opacity: 0.92;
   ">
    <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem;">
     <h3 style="margin: 0; color: rgba(212,175,55,0.9); font-size: 1.1rem;">💌 All Messages from Maryam</h3><button onclick="closeAdminPanel()" style="
         background: rgba(232,180,184,0.2);
         border: 1px solid rgba(232,180,184,0.4);
         color: rgba(232,180,184,0.8);
         padding: 0.4rem 0.8rem;
         border-radius: 0.5rem;
         cursor: pointer;
         font-size: 0.75rem;
         font-family: 'Amiri', serif;
       ">Close</button>
    </div>
    <div id="messages-list" style="
       max-height: 400px;
       overflow-y: auto;
     "></div><button onclick="clearAllMessages()" style="
      width: 100%;
      background: rgba(232,180,184,0.2);
      border: 1px solid rgba(232,180,184,0.4);
      color: rgba(232,180,184,0.8);
      padding: 0.6rem;
      border-radius: 0.5rem;
      cursor: pointer;
      font-size: 0.85rem;
      font-family: 'Amiri', serif;
      margin-top: 1rem;
      transition: all 0.3s ease;
    " onmouseover="this.style.background='rgba(232,180,184,0.4)'" onmouseout="this.style.background='rgba(232,180,184,0.2)'">مسح كل الرسائل</button>
   </div><!-- Intro Page -->
   <div id="intro-page" class="page-transition page-visible min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 500px; height: 500px; background: radial-gradient(circle, rgba(212,175,55,0.15) 0%, transparent 70%); top: -100px; right: -100px;"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 400px; height: 400px; background: radial-gradient(circle, rgba(232,180,184,0.12) 0%, transparent 70%); bottom: -80px; left: -80px; animation-delay: 2s;"></div>
    <div id="intro-hearts" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12 text-center">
     <div class="mb-12 flex items-center gap-4">
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-amber-500/50 to-transparent"></div><span class="text-amber-400/80 text-2xl animate-heartbeat">♥</span>
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-amber-500/50 to-transparent"></div>
     </div>
     <h1 id="intro-title" class="font-elegant text-4xl md:text-5xl lg:text-6xl text-amber-100/90 tracking-widest mb-8 animate-fade-in-slow" style="letter-spacing: 0.2em;">Our Little Love Story</h1>
     <p class="font-arabic text-lg md:text-xl text-rose-200/80 mb-12 max-w-xl leading-relaxed animate-fade-in-slow" style="animation-delay: 0.5s;">كل الحكايات ليها بداية لكن أجمل بداية هي اللحظة اللي دخلتِ فيها حياتي</p>
     <div class="max-w-2xl mx-auto mb-16 p-8 md:p-12 rounded-2xl" style="background: rgba(255,255,255,0.02); border: 1px solid rgba(212,175,55,0.1); backdrop-filter: blur(20px);">
      <p class="font-elegant text-xl md:text-2xl text-amber-100/80 leading-relaxed italic">"Some stories are written by fate…<br>
        ours began with a beautiful coincidence."</p>
     </div>
     <p class="font-arabic text-base md:text-lg text-rose-300/70 mb-12 max-w-xl animate-fade-in-slow" style="animation-delay: 1s;">ما كنتش أعرف إن لحظة صغيرة ممكن تبدأ حكاية كبيرة لكن من يوم ما عرفتك الدنيا بقت أجمل.</p><button onclick="transitionToPage('page1')" class="btn-romantic px-12 py-4 rounded-full font-elegant text-amber-100 tracking-widest text-base uppercase animate-slide-up" style="animation-delay: 1.5s;">Begin Our Story</button>
    </div>
   </div><!-- Page 1: Main Romantic Page -->
   <div id="page1" class="page-transition page-hidden min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 400px; height: 400px; background: radial-gradient(circle, rgba(212,175,55,0.15) 0%, transparent 70%); top: -100px; right: -100px;"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 300px; height: 300px; background: radial-gradient(circle, rgba(232,180,184,0.1) 0%, transparent 70%); bottom: -50px; left: -50px; animation-delay: 2s;"></div>
    <div id="hearts-container" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12">
     <div class="mb-8 flex items-center gap-4">
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-amber-500/50 to-transparent"></div><span class="text-amber-400/80 text-2xl animate-heartbeat">♥</span>
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-amber-500/50 to-transparent"></div>
     </div>
     <div class="mb-12 text-center">
      <div class="flex items-center justify-center gap-6 mb-6"><span class="font-elegant text-3xl md:text-4xl lg:text-5xl text-amber-100/90 tracking-widest" style="letter-spacing: 0.3em;">محمد</span> <span class="text-3xl md:text-4xl lg:text-5xl animate-heartbeat" style="color: #e8b4b8; text-shadow: 0 0 40px rgba(232,180,184,0.5);">❤</span> <span class="font-elegant text-3xl md:text-4xl lg:text-5xl text-rose-100/90 tracking-widest" style="letter-spacing: 0.3em;">مريم</span>
      </div>
      <h1 class="font-elegant text-2xl md:text-3xl lg:text-4xl text-amber-100/90 tracking-widest animate-shimmer" style="letter-spacing: 0.3em;">إليكِ يا حبيبتي</h1>
     </div>
     <div class="max-w-2xl mx-auto mb-12 p-8 md:p-12 rounded-2xl relative" style="background: rgba(255,255,255,0.02); border: 1px solid rgba(212,175,55,0.1); backdrop-filter: blur(20px);">
      <div class="absolute top-4 right-4 text-amber-500/30 text-2xl">
       ❦
      </div>
      <div class="absolute bottom-4 left-4 text-amber-500/30 text-2xl rotate-180">
       ❦
      </div>
      <div id="poem1" class="font-arabic text-xl md:text-2xl leading-loose text-rose-100/90 text-center space-y-4">
       <p class="poem-line" style="animation-delay: 0.2s;">من يوم ما دخلتِ حياتي</p>
       <p class="poem-line" style="animation-delay: 0.4s;">والعالم بقى أهدى وأجمل</p>
       <p class="poem-line" style="animation-delay: 0.6s;">كأن قلبي كان مستنيك من زمان</p>
       <p class="poem-line" style="animation-delay: 0.8s;">وكأن كل الطرق كانت بتوصل ليكِ</p>
       <p class="poem-line mt-6" style="animation-delay: 1s;">مش مجرد حب بدأ</p>
       <p class="poem-line text-amber-300/90" style="animation-delay: 1.2s;">دي حكاية عمر بتتكتب من أول يوم.</p>
      </div>
     </div>
     <div class="w-full max-w-md mx-auto text-center">
      <div class="mb-6 flex gap-2 justify-center"><button onclick="switchLoginMode('visitor')" id="visitor-tab" class="px-6 py-2 rounded-full font-elegant text-sm tracking-widest transition-all" style="background: rgba(212,175,55,0.3); border: 1px solid rgba(212,175,55,0.5); color: rgba(212,175,55,0.9);">💕 الزائرة</button> <button onclick="switchLoginMode('owner')" id="owner-tab" class="px-6 py-2 rounded-full font-elegant text-sm tracking-widest transition-all" style="background: rgba(212,175,55,0.1); border: 1px solid rgba(212,175,55,0.3); color: rgba(212,175,55,0.5);">👨‍💼 الإدارة</button>
      </div>
      <div id="visitor-login" class="login-mode active-login">
       <p class="font-elegant text-lg md:text-xl text-amber-200/70 mb-6 tracking-wide">أدخلي كلمة السر لتفتحي قلبي</p>
       <div class="relative mb-4"><input type="password" id="password-input" class="input-romantic w-full px-6 py-4 rounded-full text-center font-elegant text-lg text-amber-100 placeholder-amber-200/30" placeholder="✦ ✦ ✦ ✦ ✦">
        <div class="absolute inset-0 rounded-full pointer-events-none animate-shimmer opacity-50"></div>
       </div>
       <p id="error-message" class="text-rose-400/80 text-sm mb-4 h-5 font-arabic"></p><button onclick="checkPassword()" class="btn-romantic px-10 py-3 rounded-full font-elegant text-amber-100 tracking-widest text-sm uppercase">افتحي قلبي</button>
      </div>
      <div id="owner-login" class="login-mode" style="display: none;">
       <p class="font-elegant text-lg md:text-xl text-amber-200/70 mb-6 tracking-wide">🔐 Owner Access</p>
       <p class="font-arabic text-sm text-amber-200/60 mb-4">أدخل رقم PIN الخاص بصاحب الموقع</p>
       <div class="relative mb-4"><input type="text" id="owner-pin-input" class="input-romantic w-full px-6 py-4 rounded-full text-center font-elegant text-lg text-amber-100 placeholder-amber-200/30 tracking-widest" placeholder="0000" maxlength="4">
        <div class="absolute inset-0 rounded-full pointer-events-none animate-shimmer opacity-50"></div>
       </div>
       <p id="owner-error-message" class="text-rose-400/80 text-sm mb-4 h-5 font-arabic"></p><button onclick="checkOwnerPin()" class="btn-romantic px-10 py-3 rounded-full font-elegant text-amber-100 tracking-widest text-sm uppercase">دخول</button>
      </div>
     </div>
     <div class="mt-12 flex items-center gap-4">
      <div class="w-24 h-px bg-gradient-to-r from-transparent via-amber-500/30 to-transparent"></div><span class="text-amber-500/40 text-xs tracking-widest font-elegant">WITH ALL MY LOVE</span>
      <div class="w-24 h-px bg-gradient-to-r from-transparent via-amber-500/30 to-transparent"></div>
     </div>
    </div>
   </div><!-- Page 2: Hidden Love Page -->
   <div id="page2" class="page-transition page-hidden min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #1a0a10 0%, #2d1f2f 50%, #1a1a2e 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 500px; height: 500px; background: radial-gradient(circle, rgba(232,180,184,0.15) 0%, transparent 70%); top: -150px; left: 50%; transform: translateX(-50%);"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 350px; height: 350px; background: radial-gradient(circle, rgba(212,175,55,0.12) 0%, transparent 70%); bottom: -100px; right: -100px; animation-delay: 1.5s;"></div>
    <div id="petals-container" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div id="particles-container" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12">
     <div class="mb-8 relative"><span class="text-5xl md:text-6xl animate-heartbeat inline-block" style="color: #e8b4b8; text-shadow: 0 0 40px rgba(232,180,184,0.5);">❤</span>
      <div class="absolute inset-0 animate-pulse-glow" style="background: radial-gradient(circle, rgba(232,180,184,0.3) 0%, transparent 70%); filter: blur(20px);"></div>
     </div>
     <h2 class="font-elegant text-2xl md:text-3xl lg:text-4xl text-rose-100/90 tracking-widest mb-10 text-center" style="letter-spacing: 0.25em; text-shadow: 0 0 30px rgba(232,180,184,0.3);">في أعماق قلبي</h2>
     <div class="flex items-center gap-6 mb-10">
      <div class="w-20 h-px bg-gradient-to-r from-transparent to-rose-400/40"></div><span class="text-rose-300/60">✦</span>
      <div class="w-20 h-px bg-gradient-to-l from-transparent to-rose-400/40"></div>
     </div>
     <div class="max-w-2xl mx-auto mb-10 p-10 md:p-14 rounded-3xl relative" style="background: linear-gradient(135deg, rgba(232,180,184,0.05) 0%, rgba(212,175,55,0.03) 100%); border: 1px solid rgba(232,180,184,0.15); backdrop-filter: blur(30px); box-shadow: 0 25px 80px rgba(0,0,0,0.3);">
      <div class="absolute -top-3 -right-3 w-6 h-6 border-t-2 border-r-2 border-amber-400/30 rounded-tr-lg"></div>
      <div class="absolute -top-3 -left-3 w-6 h-6 border-t-2 border-l-2 border-amber-400/30 rounded-tl-lg"></div>
      <div class="absolute -bottom-3 -right-3 w-6 h-6 border-b-2 border-r-2 border-amber-400/30 rounded-br-lg"></div>
      <div class="absolute -bottom-3 -left-3 w-6 h-6 border-b-2 border-l-2 border-amber-400/30 rounded-bl-lg"></div>
      <div id="poem2" class="font-arabic text-xl md:text-2xl lg:text-3xl leading-loose text-rose-50/95 text-center space-y-5">
       <p class="poem-line-2" style="opacity: 0;">لو كان للحب بداية</p>
       <p class="poem-line-2 text-amber-200/90" style="opacity: 0;">فبدايتي كانت يوم ما عرفتك</p>
       <p class="poem-line-2 mt-8" style="opacity: 0;">ولو كان للقلب وطن</p>
       <p class="poem-line-2 text-rose-300/90" style="opacity: 0;">فأنتِ وطني الوحيد</p>
       <p class="poem-line-2 mt-8" style="opacity: 0;">مش مجرد شخص في حياتي</p>
       <p class="poem-line-2 text-2xl md:text-3xl lg:text-4xl" style="opacity: 0; background: linear-gradient(90deg, #e8b4b8, #d4af37, #e8b4b8); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;">أنتِ الحياة نفسها.</p>
      </div>
     </div>
     <div class="max-w-lg mx-auto text-center mb-8">
      <div class="flex items-center justify-center gap-3 mb-4"><span class="text-rose-400/50">✦</span> <span class="text-amber-400/50">♥</span> <span class="text-rose-400/50">✦</span>
      </div>
      <p class="font-elegant text-lg md:text-xl text-amber-200/70 italic tracking-wide leading-relaxed">"Every moment with you is a new page in the most beautiful love story."</p>
     </div>
     <div class="nav-buttons"><button onclick="transitionToPage('intro-page')" class="nav-btn">← البداية</button> <button onclick="transitionToPage('page3')" class="nav-btn">الصفحة التالية →</button>
     </div>
     <div style="position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); text-align: center; font-family: 'Amiri', serif; color: rgba(212,175,55,0.4); font-size: 0.85rem;">
      <p style="margin: 0;">تم التطوير من المهندس محمد عبد السلام ❤️</p>
     </div>
    </div>
   </div><!-- Page 3: Forever Page -->
   <div id="page3" class="page-transition page-hidden min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #1a0a10 0%, #2d1b2f 50%, #1a1a2e 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 500px; height: 500px; background: radial-gradient(circle, rgba(212,175,55,0.15) 0%, transparent 70%); top: -100px; left: -100px;"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 400px; height: 400px; background: radial-gradient(circle, rgba(232,180,184,0.12) 0%, transparent 70%); bottom: -80px; right: -80px; animation-delay: 2s;"></div>
    <div id="page3-hearts" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12">
     <div class="mb-8 flex items-center gap-4">
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-rose-500/50 to-transparent"></div><span class="text-rose-400/80 text-2xl animate-heartbeat">✦</span>
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-rose-500/50 to-transparent"></div>
     </div>
     <h1 class="font-elegant text-3xl md:text-4xl lg:text-5xl text-rose-100/90 tracking-widest mb-12 text-center" style="letter-spacing: 0.2em;">To the most beautiful chapter of my life</h1>
     <div class="max-w-2xl mx-auto mb-10 p-10 md:p-14 rounded-3xl relative" style="background: linear-gradient(135deg, rgba(232,180,184,0.08) 0%, rgba(212,175,55,0.04) 100%); border: 1px solid rgba(232,180,184,0.2); backdrop-filter: blur(30px); box-shadow: 0 25px 80px rgba(0,0,0,0.4);">
      <div id="poem3" class="font-arabic text-lg md:text-2xl lg:text-3xl leading-loose text-rose-50/95 text-center space-y-4">
       <p class="poem-line-2" style="opacity: 0;">ما كنتش أعرف</p>
       <p class="poem-line-2" style="opacity: 0;">إن يومين ممكن يغيروا إحساس إنسان</p>
       <p class="poem-line-2" style="opacity: 0;">لكن من يوم ما عرفتك</p>
       <p class="poem-line-2 text-amber-200/90" style="opacity: 0;">والدنيا بقت ليها معنى تاني</p>
       <p class="poem-line-2 mt-6" style="opacity: 0;">يمكن لسه في بداية الحكاية</p>
       <p class="poem-line-2" style="opacity: 0;">بس قلبي حاسس إنك أجمل صدفة</p>
       <p class="poem-line-2 text-rose-300/90" style="opacity: 0;">وأحلى بداية لعمر كامل.</p>
      </div>
     </div>
     <p class="font-elegant text-lg md:text-xl text-amber-200/70 italic mb-8 max-w-xl text-center">"This is not just the beginning of love… this is the beginning of our story."</p>
     <div class="max-w-2xl mx-auto mb-12 p-8 md:p-10 rounded-2xl" style="background: rgba(212,175,55,0.08); border: 1px solid rgba(212,175,55,0.2);">
      <p class="font-elegant text-base md:text-lg text-rose-100/80 text-center leading-relaxed"><span class="text-rose-400/90 font-bold">A message from my heart to you…</span><br><br><span id="personal-message" class="text-amber-200/70">Every moment with you feels like coming home. You're not just in my life, you're the reason my heart beats. Here's to forever with you.</span></p>
     </div>
     <div class="nav-buttons"><button onclick="transitionToPage('page2')" class="nav-btn">← رجوع</button> <button onclick="transitionToPage('page4')" class="nav-btn">التالي →</button>
     </div>
     <div style="position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); text-align: center; font-family: 'Amiri', serif; color: rgba(212,175,55,0.4); font-size: 0.85rem;">
      <p style="margin: 0;">تم التطوير من المهندس محمد عبد السلام ❤️</p>
     </div>
    </div>
   </div><!-- Page 4: Proposal Page -->
   <div id="page4" class="page-transition page-hidden min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #0a0a0a 0%, #1f0f1f 50%, #16213e 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 600px; height: 600px; background: radial-gradient(circle, rgba(232,180,184,0.18) 0%, transparent 70%); top: -150px; left: 50%; transform: translateX(-50%);"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 400px; height: 400px; background: radial-gradient(circle, rgba(212,175,55,0.12) 0%, transparent 70%); bottom: -100px; left: -100px; animation-delay: 2s;"></div>
    <div id="page4-petals" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12">
     <div class="mb-8 flex items-center gap-4">
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-rose-500/50 to-transparent"></div><span class="text-rose-400/80 text-2xl animate-heartbeat">💕</span>
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-rose-500/50 to-transparent"></div>
     </div>
     <h1 class="font-elegant text-3xl md:text-4xl lg:text-5xl text-rose-100/90 tracking-widest mb-12 text-center" style="letter-spacing: 0.2em;">A Question From My Heart</h1>
     <div class="max-w-2xl mx-auto mb-12 p-10 md:p-14 rounded-3xl relative" style="background: linear-gradient(135deg, rgba(232,180,184,0.08) 0%, rgba(212,175,55,0.04) 100%); border: 1px solid rgba(232,180,184,0.2); backdrop-filter: blur(30px);">
      <div id="poem4" class="font-arabic text-lg md:text-2xl lg:text-3xl leading-loose text-rose-50/95 text-center space-y-4">
       <p class="poem-line-2" style="opacity: 0;">يمكن لسه في أول الطريق</p>
       <p class="poem-line-2" style="opacity: 0;">ويمكن الحكاية لسه بتبدأ</p>
       <p class="poem-line-2" style="opacity: 0;">بس قلبي اختارك من غير تردد</p>
       <p class="poem-line-2 text-amber-200/90" style="opacity: 0;">وكأنك حلم كان مستنيني</p>
       <p class="poem-line-2 mt-6" style="opacity: 0;">لو كان الحب رحلة</p>
       <p class="poem-line-2 text-rose-300/90" style="opacity: 0;">فأنا عايز الرحلة دي تكمل بيكِ.</p>
      </div>
     </div>
     <p class="font-elegant text-lg md:text-xl text-amber-200/70 italic mb-8">"Some people meet by chance… but stay by destiny."</p><button onclick="showProposalMessage()" class="btn-romantic px-12 py-4 rounded-full font-elegant text-rose-100 tracking-widest text-base uppercase mb-12">Will you stay with me forever?</button>
     <div id="proposal-answer" style="opacity: 0; transition: opacity 0.8s ease-out;" class="max-w-2xl mx-auto text-center">
      <div class="p-10 md:p-14 rounded-3xl" style="background: linear-gradient(135deg, rgba(232,180,184,0.1) 0%, rgba(212,175,55,0.05) 100%); border: 1px solid rgba(232,180,184,0.25);">
       <p class="font-arabic text-lg md:text-2xl text-rose-100/95 leading-relaxed mb-6">يمكن الوقت لسه قصير بس إحساسي ناحيتك حقيقي ومهما كانت الأيام اللي جاية نفسي نعيشها سوا لأنك ببساطة أجمل حاجة حصلتلي.</p>
       <p class="font-elegant text-lg md:text-xl text-amber-300/90 italic">"Our story has just begun…"</p>
      </div>
     </div>
     <div class="nav-buttons mt-12"><button onclick="transitionToPage('page3')" class="nav-btn">← رجوع</button> <button onclick="transitionToPage('page5')" class="nav-btn">التالي →</button>
     </div>
    </div>
   </div><!-- Page 5: Time Together Page -->
   <div id="page5" class="page-transition page-hidden min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #0a0a0a 0%, #1a0a15 50%, #16213e 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 450px; height: 450px; background: radial-gradient(circle, rgba(212,175,55,0.14) 0%, transparent 70%); top: -100px; right: -100px;"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 350px; height: 350px; background: radial-gradient(circle, rgba(232,180,184,0.1) 0%, transparent 70%); bottom: -50px; left: -50px; animation-delay: 2s;"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12">
     <h1 class="font-elegant text-3xl md:text-4xl lg:text-5xl text-amber-100/90 tracking-widest mb-6 text-center" style="letter-spacing: 0.2em;">وقتنا معاً يا مريم</h1>
     <p class="font-elegant text-lg md:text-xl text-rose-200/70 mb-4 text-center italic">"كل ثانية معاكِ ذكرى جميلة."</p>
     <p class="font-arabic text-base md:text-lg text-rose-300/80 mb-12 max-w-lg text-center">يا مريم... الأيام لسه قليلة لكن كل لحظة معاكِ بتأكدلي إن البداية دي أجمل بداية ممكن تحصل في حياتي.</p>
     <div class="nav-buttons mt-12"><button onclick="transitionToPage('page4')" class="nav-btn">← رجوع</button> <button onclick="transitionToPage('page6')" class="nav-btn">التالي →</button>
     </div>
     <div style="position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); text-align: center; font-family: 'Amiri', serif; color: rgba(212,175,55,0.4); font-size: 0.85rem;">
      <p style="margin: 0;">تم التطوير من المهندس محمد عبد السلام ❤️</p>
     </div>
    </div>
   </div><!-- Page 6: Secret Message Page -->
   <div id="page6" class="page-transition page-hidden min-h-full w-full relative overflow-hidden" style="background: linear-gradient(135deg, #0f0505 0%, #1f0f1f 50%, #0a0a1a 100%);">
    <div class="glow-orb animate-pulse-glow" style="width: 600px; height: 600px; background: radial-gradient(circle, rgba(232,180,184,0.18) 0%, transparent 70%); top: -200px; left: -200px;"></div>
    <div class="glow-orb animate-pulse-glow" style="width: 400px; height: 400px; background: radial-gradient(circle, rgba(212,175,55,0.12) 0%, transparent 70%); bottom: -100px; right: -100px; animation-delay: 2s;"></div>
    <div id="page6-hearts" class="absolute inset-0 pointer-events-none overflow-hidden"></div>
    <div class="relative z-10 min-h-full flex flex-col items-center justify-center px-4 py-12">
     <div class="mb-8 flex items-center gap-4">
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-rose-500/50 to-transparent"></div><span class="text-rose-400/80 text-3xl animate-heartbeat">🤫</span>
      <div class="w-16 h-px bg-gradient-to-r from-transparent via-rose-500/50 to-transparent"></div>
     </div>
     <h1 class="font-elegant text-3xl md:text-4xl lg:text-5xl text-rose-100/90 tracking-widest mb-12 text-center" style="letter-spacing: 0.2em;">A Secret Message For You</h1>
     <div class="max-w-2xl mx-auto mb-10 p-10 md:p-14 rounded-3xl relative" style="background: linear-gradient(135deg, rgba(232,180,184,0.12) 0%, rgba(212,175,55,0.05) 100%); border: 1px solid rgba(232,180,184,0.25); backdrop-filter: blur(30px); box-shadow: 0 25px 80px rgba(0,0,0,0.5);">
      <div id="poem6" class="font-arabic text-lg md:text-2xl lg:text-3xl leading-loose text-rose-50/95 text-center space-y-4">
       <p class="poem-line-2" style="opacity: 0;">لو سألتني</p>
       <p class="poem-line-2" style="opacity: 0;">إيه أجمل حاجة حصلتلي</p>
       <p class="poem-line-2 text-amber-200/90" style="opacity: 0;">هقولك إنك دخلتِ حياتي</p>
       <p class="poem-line-2 mt-6" style="opacity: 0;">وغيرتيها للأحسن</p>
       <p class="poem-line-2" style="opacity: 0;">وجودك بس</p>
       <p class="poem-line-2 text-rose-300/90" style="opacity: 0;">بيخلي الدنيا أخف وأجمل.</p>
      </div>
     </div>
     <p class="font-elegant text-lg md:text-xl text-amber-200/70 italic mb-8 text-center">"Some people change our lives forever… you are one of them."</p>
     <p class="font-elegant text-base md:text-lg text-rose-300/80 mb-8 text-center">"Thank you for being part of my world."</p>
     <div class="max-w-2xl mx-auto mb-12 p-10 md:p-12 rounded-2xl" style="background: linear-gradient(135deg, rgba(232,180,184,0.15) 0%, rgba(212,175,55,0.08) 100%); border: 1px solid rgba(212,175,55,0.2);">
      <div class="mb-10 text-center">
       <div style="display: inline-block; position: relative;">
        <div style="
         font-size: 6rem;
         animation: heartbeat 1.2s ease-in-out infinite;
         text-shadow: 0 0 60px rgba(232,180,184,0.6), 0 0 40px rgba(212,175,55,0.4);
         filter: drop-shadow(0 10px 30px rgba(232,180,184,0.4));
        ">
         ❤️
        </div>
        <div style="
         position: absolute;
         top: 50%;
         left: 50%;
         transform: translate(-50%, -50%);
         font-family: 'Amiri', serif;
         font-size: 1.2rem;
         color: rgba(255, 255, 255, 0.95);
         font-weight: bold;
         text-align: center;
         white-space: nowrap;
         text-shadow: 0 2px 8px rgba(0,0,0,0.4);
         letter-spacing: 0.05em;
        ">
         <div style="font-size: 0.9rem; line-height: 1.3;">
          هفضل
         </div>
         <div style="font-size: 0.9rem; line-height: 1.3;">
          جمبك
         </div>
         <div style="font-size: 0.85rem; margin-top: 0.2rem;">
          دايماً
         </div>
        </div>
       </div>
      </div>
      <div class="mb-8 text-center">
       <p class="font-elegant text-lg md:text-xl text-amber-300/90 mb-8">⏳ عدادنا الجميل ⏳</p>
       <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; max-width: 500px; margin: 0 auto;">
        <div style="background: linear-gradient(135deg, rgba(232,180,184,0.15) 0%, rgba(212,175,55,0.08) 100%); border: 2px solid rgba(232,180,184,0.35); border-radius: 1.2rem; padding: 1.5rem; box-shadow: 0 10px 40px rgba(232,180,184,0.15), inset 0 1px 10px rgba(255,255,255,0.1); transition: all 0.4s ease;">
         <div id="page6-years" style="font-size: 2.8rem; font-weight: 900; color: #e8b4b8; font-family: 'Cormorant Garamond', serif; letter-spacing: 0.15em; text-shadow: 0 2px 10px rgba(232,180,184,0.3);">
          00
         </div>
         <div style="font-size: 0.8rem; color: rgba(232,180,184,0.75); text-transform: uppercase; margin-top: 0.5rem; font-family: 'Amiri', serif; letter-spacing: 0.15em; font-weight: bold;">
          السنوات
         </div>
        </div>
        <div style="background: linear-gradient(135deg, rgba(212,175,55,0.15) 0%, rgba(232,180,184,0.08) 100%); border: 2px solid rgba(212,175,55,0.35); border-radius: 1.2rem; padding: 1.5rem; box-shadow: 0 10px 40px rgba(212,175,55,0.15), inset 0 1px 10px rgba(255,255,255,0.1); transition: all 0.4s ease;">
         <div id="page6-months" style="font-size: 2.8rem; font-weight: 900; color: #d4af37; font-family: 'Cormorant Garamond', serif; letter-spacing: 0.15em; text-shadow: 0 2px 10px rgba(212,175,55,0.3);">
          00
         </div>
         <div style="font-size: 0.8rem; color: rgba(212,175,55,0.75); text-transform: uppercase; margin-top: 0.5rem; font-family: 'Amiri', serif; letter-spacing: 0.15em; font-weight: bold;">
          الأشهر
         </div>
        </div>
        <div style="background: linear-gradient(135deg, rgba(232,180,184,0.15) 0%, rgba(212,175,55,0.08) 100%); border: 2px solid rgba(232,180,184,0.35); border-radius: 1.2rem; padding: 1.5rem; box-shadow: 0 10px 40px rgba(232,180,184,0.15), inset 0 1px 10px rgba(255,255,255,0.1); transition: all 0.4s ease;">
         <div id="page6-weeks" style="font-size: 2.8rem; font-weight: 900; color: #e8b4b8; font-family: 'Cormorant Garamond', serif; letter-spacing: 0.15em; text-shadow: 0 2px 10px rgba(232,180,184,0.3);">
          00
         </div>
         <div style="font-size: 0.8rem; color: rgba(232,180,184,0.75); text-transform: uppercase; margin-top: 0.5rem; font-family: 'Amiri', serif; letter-spacing: 0.15em; font-weight: bold;">
          الأسابيع
         </div>
        </div>
        <div style="background: linear-gradient(135deg, rgba(212,175,55,0.15) 0%, rgba(232,180,184,0.08) 100%); border: 2px solid rgba(212,175,55,0.35); border-radius: 1.2rem; padding: 1.5rem; box-shadow: 0 10px 40px rgba(212,175,55,0.15), inset 0 1px 10px rgba(255,255,255,0.1); transition: all 0.4s ease;">
         <div id="page6-days" style="font-size: 2.8rem; font-weight: 900; color: #d4af37; font-family: 'Cormorant Garamond', serif; letter-spacing: 0.15em; text-shadow: 0 2px 10px rgba(212,175,55,0.3);">
          00
         </div>
         <div style="font-size: 0.8rem; color: rgba(212,175,55,0.75); text-transform: uppercase; margin-top: 0.5rem; font-family: 'Amiri', serif; letter-spacing: 0.15em; font-weight: bold;">
          الأيام
         </div>
        </div>
        <div style="background: linear-gradient(135deg, rgba(232,180,184,0.15) 0%, rgba(212,175,55,0.08) 100%); border: 2px solid rgba(232,180,184,0.35); border-radius: 1.2rem; padding: 1.5rem; box-shadow: 0 10px 40px rgba(232,180,184,0.15), inset 0 1px 10px rgba(255,255,255,0.1); transition: all 0.4s ease;">
         <div id="page6-hours" style="font-size: 2.8rem; font-weight: 900; color: #e8b4b8; font-family: 'Cormorant Garamond', serif; letter-spacing: 0.15em; text-shadow: 0 2px 10px rgba(232,180,184,0.3);">
          00
         </div>
         <div style="font-size: 0.8rem; color: rgba(232,180,184,0.75); text-transform: uppercase; margin-top: 0.5rem; font-family: 'Amiri', serif; letter-spacing: 0.15em; font-weight: bold;">
          الساعات
         </div>
        </div>
        <div style="background: linear-gradient(135deg, rgba(212,175,55,0.15) 0%, rgba(232,180,184,0.08) 100%); border: 2px solid rgba(212,175,55,0.35); border-radius: 1.2rem; padding: 1.5rem; box-shadow: 0 10px 40px rgba(212,175,55,0.15), inset 0 1px 10px rgba(255,255,255,0.1); transition: all 0.4s ease;">
         <div id="page6-minutes" style="font-size: 2.8rem; font-weight: 900; color: #d4af37; font-family: 'Cormorant Garamond', serif; letter-spacing: 0.15em; text-shadow: 0 2px 10px rgba(212,175,55,0.3);">
          00
         </div>
         <div style="font-size: 0.8rem; color: rgba(212,175,55,0.75); text-transform: uppercase; margin-top: 0.5rem; font-family: 'Amiri', serif; letter-spacing: 0.15em; font-weight: bold;">
          الدقايق
         </div>
        </div>
       </div>
      </div>
      <p class="font-elegant text-lg md:text-xl text-amber-300/90 mb-6 text-center">✦ Write Your Message to Her ✦</p><textarea id="user-message" class="input-romantic w-full px-6 py-4 rounded-lg font-arabic text-base text-amber-100 placeholder-amber-200/30 resize-none" placeholder="اكتبي رسالتك الخاصة هنا..." style="height: 120px; background: rgba(255,255,255,0.05); border: 1px solid rgba(212,175,55,0.3);"></textarea> <button onclick="sendMessage()" class="btn-romantic w-full mt-4 px-6 py-3 rounded-lg font-elegant text-amber-100 tracking-widest text-sm uppercase">💌 Send Message</button>
      <div id="message-status" class="mt-4 text-center text-sm font-arabic" style="color: rgba(232,180,184,0.6); height: 20px;"></div>
     </div>
     <div class="nav-buttons"><button onclick="transitionToPage('page5')" class="nav-btn">← رجوع</button> <button onclick="transitionToPage('intro-page')" class="nav-btn">إبدأ من جديد ↻</button>
     </div>
     <div style="position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); text-align: center; font-family: 'Amiri', serif; color: rgba(212,175,55,0.4); font-size: 0.85rem;">
      <p style="margin: 0;">تم التطوير من المهندس محمد عبد السلام ❤️</p>
     </div>
    </div>
   </div>
  </div>
  <script>
    const defaultConfig = {
      her_name: 'Maryam',
      website_title: 'Our Little Love Story',
      website_subtitle: 'كل الحكايات ليها بداية',
      relationship_start_date: '2024-01-15',
      first_talk_date: '2024-03-04 12:41',
      visitor_password: 'love',
      personal_message: 'Every moment with you feels like coming home. You\'re not just in my life, you\'re the reason my heart beats. Here\'s to forever with you.',
      background_color: '#0a0a0a',
      accent_color: '#d4af37',
      text_color: '#fef3e2',
      secondary_color: '#e8b4b8',
      surface_color: '#1a1a2e',
      font_family: 'Amiri',
      font_size: 18,
      admin_pin_code: '1212'
    };

    let currentPage = 'intro-page';

    // Floating Timer removed - now only counter on page 5

    // Personalization function
    function personalizeForMaryam(config) {
      const herName = config.her_name || 'Maryam';
      const introTitle = document.getElementById('intro-title');
      if (introTitle) {
        introTitle.textContent = `Our Little Love Story`;
      }
      
      // Update Page 5 content
      const page5Title = document.querySelector('#page5 h1');
      if (page5Title) {
        page5Title.textContent = config.page5_title || 'وقتنا معاً يا مريم';
      }
      
      const page5Subtitle = document.querySelector('#page5 .font-elegant.text-lg.md\\:text-xl');
      if (page5Subtitle) {
        page5Subtitle.textContent = config.page5_subtitle || 'كل ثانية معاكِ ذكرى جميلة';
      }
      
      const page5Description = document.querySelector('#page5 .font-arabic.text-base.md\\:text-lg');
      if (page5Description) {
        page5Description.textContent = config.page5_description || 'يا مريم... الأيام لسه قليلة لكن كل لحظة معاكِ بتأكدلي إن البداية دي أجمل بداية ممكن تحصل في حياتي.';
      }
    }

    // Create floating hearts
    function createHearts(containerId) {
      const container = document.getElementById(containerId);
      if (!container) return;
      
      const hearts = ['♥', '♡', '❤', '💕'];
      container.innerHTML = '';
      
      for (let i = 0; i < 12; i++) {
        const heart = document.createElement('div');
        heart.className = 'heart-particle animate-float';
        heart.textContent = hearts[Math.floor(Math.random() * hearts.length)];
        heart.style.left = Math.random() * 100 + '%';
        heart.style.top = Math.random() * 100 + '%';
        heart.style.color = `rgba(212, 175, 55, ${0.1 + Math.random() * 0.2})`;
        heart.style.animationDelay = Math.random() * 6 + 's';
        heart.style.animationDuration = (4 + Math.random() * 4) + 's';
        heart.style.fontSize = (1 + Math.random() * 1.5) + 'rem';
        container.appendChild(heart);
      }
    }

    // Create rose petals
    function createPetals(containerId) {
      const container = document.getElementById(containerId);
      if (!container) return;
      
      container.innerHTML = '';
      for (let i = 0; i < 15; i++) {
        const petal = document.createElement('div');
        petal.className = 'rose-petal animate-drift';
        petal.style.left = Math.random() * 100 + '%';
        petal.style.animationDelay = Math.random() * 15 + 's';
        petal.style.animationDuration = (12 + Math.random() * 8) + 's';
        petal.style.transform = `scale(${0.5 + Math.random() * 0.8})`;
        container.appendChild(petal);
      }
    }

    // Animate poem lines
    function animatePoemLines(containerId) {
      const lines = document.querySelectorAll(`#${containerId} .poem-line-2`);
      lines.forEach((line, index) => {
        setTimeout(() => {
          line.style.transition = 'opacity 0.8s ease-out, transform 0.8s ease-out';
          line.style.opacity = '1';
          line.style.transform = 'translateY(0)';
        }, 300 + index * 200);
      });
    }

    // Page transition
    function transitionToPage(pageId) {
      const currentPageEl = document.getElementById(currentPage);
      const nextPageEl = document.getElementById(pageId);
      
      if (currentPageEl) {
        currentPageEl.classList.remove('page-visible');
        currentPageEl.classList.add('page-hidden');
      }
      
      setTimeout(() => {
        if (nextPageEl) {
          nextPageEl.classList.remove('page-hidden');
          nextPageEl.classList.add('page-visible');
          
          // Initialize page-specific animations
          if (pageId === 'page2') {
            createPetals('petals-container');
            animatePoemLines('poem2');
          } else if (pageId === 'page3') {
            createHearts('page3-hearts');
            animatePoemLines('poem3');
          } else if (pageId === 'page4') {
            createPetals('page4-petals');
            animatePoemLines('poem4');
          } else if (pageId === 'page6') {
            createHearts('page6-hearts');
            animatePoemLines('poem6');
            startPage6Counter();
          }
        }
        
        currentPage = pageId;
      }, 500);
    }

    // Password check
    function checkPassword() {
      const input = document.getElementById('password-input');
      const error = document.getElementById('error-message');
      
      if (!input) return;
      
      // Get the correct password from SDK config first, then fall back to default
      let correctPassword = defaultConfig.visitor_password;
      
      if (window.elementSdk && window.elementSdk.config) {
        correctPassword = window.elementSdk.config.visitor_password || defaultConfig.visitor_password;
      }
      
      const enteredPassword = input.value.trim();
      
      if (enteredPassword === correctPassword) {
        if (error) error.textContent = '';
        input.value = '';
        transitionToPage('page2');
      } else {
        if (error) error.textContent = 'جربي تاني يا قلبي 💕';
        input.classList.add('error-shake');
        setTimeout(() => input.classList.remove('error-shake'), 500);
        input.value = '';
      }
    }

    // Proposal message
    function showProposalMessage() {
      const answer = document.getElementById('proposal-answer');
      answer.style.opacity = '1';
    }

    // Storage for messages
    let allMessages = JSON.parse(localStorage.getItem('love-messages')) || [];

    // Remove specific versions
    function removeMessageVersions(versions) {
      allMessages = allMessages.filter((msg, index) => {
        const msgNumber = allMessages.length - index;
        return !versions.includes(msgNumber);
      });
      localStorage.setItem('love-messages', JSON.stringify(allMessages));
    }

    // Remove versions 36, 37, 38 on load
    removeMessageVersions([36, 37, 38]);

    // Show floating notification
    function showFloatingNotification() {
      const container = document.body;
      const notification = document.createElement('div');
      notification.className = 'floating-notification';
      
      notification.innerHTML = `
        <div class="notification-box">
          <div class="notification-emoji">❤️</div>
          <p class="notification-text">بحبك يابنت قلبي 😘</p>
          <div class="notification-emoji">❤️</div>
        </div>
      `;
      
      container.appendChild(notification);
      
      // Create heart burst particles
      for (let i = 0; i < 12; i++) {
        const particle = document.createElement('div');
        particle.className = 'heart-burst-particle';
        particle.textContent = '❤️';
        particle.style.left = 'calc(50% + ' + (Math.random() - 0.5) * 200 + 'px)';
        particle.style.top = 'calc(50% + ' + (Math.random() - 0.5) * 200 + 'px)';
        particle.style.animation = `heart-burst ${1.5 + Math.random() * 1}s ease-out forwards`;
        container.appendChild(particle);
      }
      
      // Remove after animation
      setTimeout(() => {
        notification.remove();
        document.querySelectorAll('.heart-burst-particle').forEach(p => p.remove());
      }, 4000);
    }
    
    // Send message function
    function sendMessage() {
      const messageInput = document.getElementById('user-message');
      const statusDiv = document.getElementById('message-status');
      const message = messageInput.value.trim();
      
      if (!message) {
        statusDiv.textContent = 'اكتبي رسالة قبل ما تبعتيها ♥';
        statusDiv.style.color = 'rgba(232, 180, 184, 0.8)';
        return;
      }
      
      // Disable button during submission
      const btn = event.target;
      btn.disabled = true;
      btn.style.opacity = '0.5';
      statusDiv.textContent = 'بتتبعت الرسالة...';
      statusDiv.style.color = 'rgba(212, 175, 55, 0.7)';
      
      // Simulate sending (in real scenario, this would send to a backend)
      setTimeout(() => {
        statusDiv.textContent = '✓ تم استقبال رسالتك بنجاح! شكراً ♥';
        statusDiv.style.color = 'rgba(232, 180, 184, 0.9)';
        messageInput.value = '';
        btn.disabled = false;
        btn.style.opacity = '1';
        
        // Show floating notification
        showFloatingNotification();
        
        // Save message to storage
        const newMessage = {
          id: Date.now(),
          text: message,
          timestamp: new Date().toLocaleString('ar-EG'),
          date: new Date().toISOString()
        };
        allMessages.push(newMessage);
        localStorage.setItem('love-messages', JSON.stringify(allMessages));
        
        // Reset message after 3 seconds
        setTimeout(() => {
          statusDiv.textContent = '';
        }, 3000);
      }, 1500);
    }

    // Admin panel
    let isAdminLoggedIn = false;

    function switchLoginMode(mode) {
      const visitorLogin = document.getElementById('visitor-login');
      const ownerLogin = document.getElementById('owner-login');
      const visitorTab = document.getElementById('visitor-tab');
      const ownerTab = document.getElementById('owner-tab');
      
      if (mode === 'visitor') {
        visitorLogin.classList.add('active-login');
        ownerLogin.classList.remove('active-login');
        visitorTab.style.background = 'rgba(212,175,55,0.3)';
        visitorTab.style.borderColor = 'rgba(212,175,55,0.5)';
        visitorTab.style.color = 'rgba(212,175,55,0.9)';
        ownerTab.style.background = 'rgba(212,175,55,0.1)';
        ownerTab.style.borderColor = 'rgba(212,175,55,0.3)';
        ownerTab.style.color = 'rgba(212,175,55,0.5)';
        document.getElementById('owner-pin-input').value = '';
        document.getElementById('owner-error-message').textContent = '';
      } else {
        ownerLogin.classList.add('active-login');
        visitorLogin.classList.remove('active-login');
        ownerTab.style.background = 'rgba(212,175,55,0.3)';
        ownerTab.style.borderColor = 'rgba(212,175,55,0.5)';
        ownerTab.style.color = 'rgba(212,175,55,0.9)';
        visitorTab.style.background = 'rgba(212,175,55,0.1)';
        visitorTab.style.borderColor = 'rgba(212,175,55,0.3)';
        visitorTab.style.color = 'rgba(212,175,55,0.5)';
        document.getElementById('password-input').value = '';
        document.getElementById('error-message').textContent = '';
      }
    }

    function checkOwnerPin() {
      const input = document.getElementById('owner-pin-input');
      const errorDiv = document.getElementById('owner-error-message');
      
      // Get the correct PIN from SDK config first, then fall back to default
      let correctPin = defaultConfig.admin_pin_code || '1234';
      
      if (window.elementSdk && window.elementSdk.config) {
        correctPin = window.elementSdk.config.admin_pin_code || defaultConfig.admin_pin_code || '1234';
      }
      
      const enteredPin = input.value.trim();
      
      if (enteredPin === correctPin) {
        errorDiv.textContent = '';
        document.getElementById('admin-panel').style.display = 'block';
        isAdminLoggedIn = true;
        displayAllMessages();
        input.value = '';
      } else {
        errorDiv.textContent = 'رقم الـ PIN غير صحيح!';
        input.classList.add('error-shake');
        setTimeout(() => input.classList.remove('error-shake'), 500);
        input.value = '';
      }
    }

    function toggleAdminPanel() {
      switchLoginMode('owner');
    }

    function closeAdminLogin() {
      document.getElementById('owner-pin-input').value = '';
      document.getElementById('owner-error-message').textContent = '';
    }

    function closeAdminPanel() {
      const adminPanel = document.getElementById('admin-panel');
      if (adminPanel) {
        adminPanel.style.display = 'none';
      }
      isAdminLoggedIn = false;
    }

    function checkAdminPassword() {
      checkOwnerPin();
    }

    document.addEventListener('DOMContentLoaded', () => {
      // Admin access completely disabled and removed
    });

    // Counter logic - starts from 1 day, 13 hours, 56 minutes
    function startCounter() {
      // Base reference time: 1 day, 13 hours, 56 minutes ago
      const baseOffset = (1 * 24 * 60 * 60 * 1000) + (13 * 60 * 60 * 1000) + (56 * 60 * 1000);
      const startDate = new Date(Date.now() - baseOffset);
      
      function updateCounter() {
        const currentTime = new Date();
        const diff = currentTime - startDate;
        
        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
        const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
        const seconds = Math.floor((diff % (1000 * 60)) / 1000);
        
        const daysEl = document.getElementById('days');
        const hoursEl = document.getElementById('hours');
        const minutesEl = document.getElementById('minutes');
        const secondsEl = document.getElementById('seconds');
        
        if (daysEl) daysEl.textContent = String(days).padStart(2, '0');
        if (hoursEl) hoursEl.textContent = String(hours).padStart(2, '0');
        if (minutesEl) minutesEl.textContent = String(minutes).padStart(2, '0');
        if (secondsEl) secondsEl.textContent = String(seconds).padStart(2, '0');
      }
      
      updateCounter();
      setInterval(updateCounter, 1000);
    }

    // Page 6 Counter - From March 4, 2026 at 12:41 PM
    function startPage6Counter() {
      // Start date: March 4, 2026 at 12:41:00 (noon)
      const startDate = new Date('2026-03-04T12:41:00').getTime();
      
      // Save to localStorage for persistence
      if (!localStorage.getItem('counterStartDate')) {
        localStorage.setItem('counterStartDate', startDate);
      }
      
      function updatePage6Counter() {
        const currentTime = new Date().getTime();
        const savedStartDate = parseInt(localStorage.getItem('counterStartDate') || startDate);
        const diff = currentTime - savedStartDate;
        
        if (diff < 0) {
          // Counter hasn't started yet
          document.getElementById('page6-years').textContent = '00';
          document.getElementById('page6-months').textContent = '00';
          document.getElementById('page6-weeks').textContent = '00';
          document.getElementById('page6-days').textContent = '00';
          document.getElementById('page6-hours').textContent = '00';
          document.getElementById('page6-minutes').textContent = '00';
          return;
        }
        
        const msPerSecond = 1000;
        const msPerMinute = 60 * msPerSecond;
        const msPerHour = 60 * msPerMinute;
        const msPerDay = 24 * msPerHour;
        const msPerWeek = 7 * msPerDay;
        
        // Get start and current dates
        const startDateTime = new Date(savedStartDate);
        const currentDateTime = new Date(currentTime);
        
        // Calculate years and months with precision
        let years = currentDateTime.getFullYear() - startDateTime.getFullYear();
        let months = currentDateTime.getMonth() - startDateTime.getMonth();
        let days = currentDateTime.getDate() - startDateTime.getDate();
        
        // Adjust for negative days
        if (days < 0) {
          months--;
          const prevMonthDate = new Date(currentDateTime.getFullYear(), currentDateTime.getMonth(), 0);
          days += prevMonthDate.getDate();
        }
        
        // Adjust for negative months
        if (months < 0) {
          years--;
          months += 12;
        }
        
        // Calculate weeks from remaining days
        const weeks = Math.floor(days / 7);
        const remainingDays = days % 7;
        
        // Get current time of day
        const hours = currentDateTime.getHours();
        const minutes = currentDateTime.getMinutes();
        
        // Get start time of day
        const startHours = startDateTime.getHours();
        const startMinutes = startDateTime.getMinutes();
        
        // Calculate actual hours and minutes elapsed today
        let actualHours = hours - startHours;
        let actualMinutes = minutes - startMinutes;
        
        // Adjust for time wrap-around
        if (actualMinutes < 0) {
          actualHours--;
          actualMinutes += 60;
        }
        
        if (actualHours < 0) {
          actualHours += 24;
        }
        
        // Update DOM
        const yearsEl = document.getElementById('page6-years');
        const monthsEl = document.getElementById('page6-months');
        const weeksEl = document.getElementById('page6-weeks');
        const daysEl = document.getElementById('page6-days');
        const hoursEl = document.getElementById('page6-hours');
        const minutesEl = document.getElementById('page6-minutes');
        
        if (yearsEl) yearsEl.textContent = String(years).padStart(2, '0');
        if (monthsEl) monthsEl.textContent = String(months).padStart(2, '0');
        if (weeksEl) weeksEl.textContent = String(weeks).padStart(2, '0');
        if (daysEl) daysEl.textContent = String(remainingDays).padStart(2, '0');
        if (hoursEl) hoursEl.textContent = String(actualHours).padStart(2, '0');
        if (minutesEl) minutesEl.textContent = String(actualMinutes).padStart(2, '0');
      }
      
      // Update immediately
      updatePage6Counter();
      
      // Update every second for accuracy
      if (window.page6CounterInterval) clearInterval(window.page6CounterInterval);
      window.page6CounterInterval = setInterval(updatePage6Counter, 1000);
    }
    
    // Clear any existing intervals when starting new counter
    function clearPage6Counter() {
      if (window.page6CounterInterval) {
        clearInterval(window.page6CounterInterval);
      }
    }

    // Event listeners
    const passwordInput = document.getElementById('password-input');
    if (passwordInput) {
      passwordInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') checkPassword();
      });
    }

    const ownerPinInput = document.getElementById('owner-pin-input');
    if (ownerPinInput) {
      ownerPinInput.addEventListener('keypress', (e) => {
        if (e.key === 'Enter') checkOwnerPin();
      });
    }

    // Initialize intro page hearts
    createHearts('intro-hearts');

    // Personalize for Maryam
    personalizeForMaryam(defaultConfig);

    // Element SDK Integration
    async function onConfigChange(config) {
      personalizeForMaryam(config);
      
      const personalMsg = document.getElementById('personal-message');
      if (personalMsg) {
        personalMsg.textContent = config.personal_message || defaultConfig.personal_message;
      }
      
      const customFont = config.font_family || defaultConfig.font_family;
      document.querySelectorAll('.font-arabic').forEach(el => {
        el.style.fontFamily = `${customFont}, serif`;
      });
      
      const baseSize = config.font_size || defaultConfig.font_size;
      document.querySelectorAll('[id^="poem"] p').forEach(el => {
        el.style.fontSize = `${baseSize * 1.1}px`;
      });
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => { config.background_color = value; window.elementSdk.setConfig({ background_color: value }); }
          },
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => { config.surface_color = value; window.elementSdk.setConfig({ surface_color: value }); }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => { config.text_color = value; window.elementSdk.setConfig({ text_color: value }); }
          },
          {
            get: () => config.accent_color || defaultConfig.accent_color,
            set: (value) => { config.accent_color = value; window.elementSdk.setConfig({ accent_color: value }); }
          },
          {
            get: () => config.secondary_color || defaultConfig.secondary_color,
            set: (value) => { config.secondary_color = value; window.elementSdk.setConfig({ secondary_color: value }); }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => { config.font_family = value; window.elementSdk.setConfig({ font_family: value }); }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => { config.font_size = value; window.elementSdk.setConfig({ font_size: value }); }
        }
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ['her_name', config.her_name || defaultConfig.her_name],
        ['website_title', config.website_title || defaultConfig.website_title],
        ['website_subtitle', config.website_subtitle || defaultConfig.website_subtitle],
        ['relationship_start_date', config.relationship_start_date || defaultConfig.relationship_start_date],
        ['visitor_password', config.visitor_password || defaultConfig.visitor_password],
        ['admin_pin_code', config.admin_pin_code || defaultConfig.admin_pin_code],
        ['personal_message', config.personal_message || defaultConfig.personal_message],
        ['page5_title', config.page5_title || 'وقتنا معاً يا مريم'],
        ['page5_subtitle', config.page5_subtitle || 'كل ثانية معاكِ ذكرى جميلة'],
        ['page5_description', config.page5_description || 'يا مريم... الأيام لسه قليلة لكن كل لحظة معاكِ بتأكدلي إن البداية دي أجمل بداية ممكن تحصل في حياتي.']
      ]);
    }

    // Initialize SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9da63ecde3a2e22d',t:'MTc3MzE4Njg3NC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
