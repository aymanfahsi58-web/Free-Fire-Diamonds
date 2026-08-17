<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مركز شحن جواهر فري فاير | Free Fire Hub</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800;900&display=swap" rel="stylesheet">
    <style>
        :root {
            --ff-gold: #fbbf24;
            --ff-dark: #0f172a;
            --ff-card: rgba(30, 41, 59, 0.7);
        }
        body {
            font-family: 'Tajawal', sans-serif;
            background-color: var(--ff-dark);
            color: white;
            background-image: 
                radial-gradient(circle at 15% 50%, rgba(251, 191, 36, 0.08), transparent 25%),
                radial-gradient(circle at 85% 30%, rgba(6, 182, 212, 0.08), transparent 25%);
            background-attachment: fixed;
            overflow-x: hidden;
        }
        /* تأثير الزجاج */
        .glass-panel {
            background: var(--ff-card);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
        }
        /* تأثيرات التوهج */
        .glow-gold { text-shadow: 0 0 10px rgba(251, 191, 36, 0.5); }
        .glow-cyan { text-shadow: 0 0 10px rgba(6, 182, 212, 0.5); }
        .box-glow-gold { box-shadow: 0 0 15px rgba(251, 191, 36, 0.3); }
        
        /* شريط التمرير المخصص */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 10px; }
        
        /* تأثير النبض للإشعارات */
        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }
        .toast-notification {
            animation: slideIn 0.5s ease-out forwards;
        }

        /* تأثير الكتابة في واجهة الأوامر */
        .terminal-text::after {
            content: '|';
            animation: blink 1s step-start infinite;
        }
        @keyframes blink { 50% { opacity: 0; } }
        
        /* تحديد العناصر */
        .selectable-card { transition: all 0.3s ease; }
        .selectable-card.selected {
            border-color: var(--ff-gold);
            background: rgba(251, 191, 36, 0.1);
            transform: translateY(-2px);
            box-shadow: 0 10px 15px -3px rgba(251, 191, 36, 0.2);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col relative pb-20 md:pb-0">

    <!-- شريط الإشعارات الجانبي (وهمي) -->
    <div id="toast-container" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- الرأس (Header) -->
    <nav class="glass-panel sticky top-0 z-40 border-b border-slate-800/50">
        <div class="max-w-5xl mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-yellow-400 to-orange-600 flex items-center justify-center shadow-lg box-glow-gold">
                    <i class="fa-solid fa-gem text-white text-2xl"></i>
                </div>
                <div>
                    <h1 class="text-xl font-black tracking-wide text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 to-yellow-600">فري فاير برو</h1>
                    <p class="text-[10px] text-slate-400 font-mono">V 5.2.0 SERVER: ONLINE</p>
                </div>
            </div>
            <div class="hidden md:flex items-center gap-4 text-sm font-bold">
                <span class="flex items-center gap-2 text-emerald-400 bg-emerald-400/10 px-3 py-1.5 rounded-full border border-emerald-400/20">
                    <span class="w-2 h-2 bg-emerald-400 rounded-full animate-pulse"></span>
                    السيرفر متصل
                </span>
                <span class="text-slate-300">مستخدمين نشطين: <span class="text-white" id="active-users">1,402</span></span>
            </div>
        </div>
    </nav>

    <!-- المحتوى الرئيسي -->
    <main class="flex-grow flex items-center justify-center p-4">
        <div class="w-full max-w-3xl glass-panel rounded-3xl p-1 overflow-hidden relative">
            
            <!-- تنبيه أمني -->
            <div class="bg-red-500/10 border-b border-red-500/20 p-3 text-center">
                <p class="text-red-400 text-xs md:text-sm font-bold flex items-center justify-center gap-2">
                    <i class="fa-solid fa-triangle-exclamation"></i>
                    تنبيه: هذا الموقع هو محاكاة (مقلب) لأغراض الترفيه. لا تشارك كلمة مرورك أبداً.
                </p>
            </div>

            <div class="p-6 md:p-10">
                <!-- الخطوات -->
                <div class="flex justify-between items-center mb-10 relative">
                    <div class="absolute top-1/2 left-0 right-0 h-1 bg-slate-800 -z-10 -translate-y-1/2 rounded-full"></div>
                    <div class="absolute top-1/2 right-0 h-1 bg-yellow-500 -z-10 -translate-y-1/2 rounded-full transition-all duration-500" id="progress-line" style="width: 0%;"></div>
                    
                    <div class="flex flex-col items-center gap-2 step-indicator" id="ind-1">
                        <div class="w-10 h-10 rounded-full bg-yellow-500 text-slate-900 font-black flex items-center justify-center text-lg shadow-lg">1</div>
                        <span class="text-xs font-bold text-yellow-500">الحساب</span>
                    </div>
                    <div class="flex flex-col items-center gap-2 step-indicator opacity-50" id="ind-2">
                        <div class="w-10 h-10 rounded-full bg-slate-800 text-slate-400 font-black flex items-center justify-center text-lg transition-colors">2</div>
                        <span class="text-xs font-bold text-slate-400 transition-colors">الموارد</span>
                    </div>
                    <div class="flex flex-col items-center gap-2 step-indicator opacity-50" id="ind-3">
                        <div class="w-10 h-10 rounded-full bg-slate-800 text-slate-400 font-black flex items-center justify-center text-lg transition-colors">3</div>
                        <span class="text-xs font-bold text-slate-400 transition-colors">المعالجة</span>
                    </div>
                </div>

                <!-- الخطوة 1: معلومات الحساب -->
                <div id="step-1" class="space-y-8 animate-fade-in">
                    <div class="text-center">
                        <h2 class="text-2xl md:text-3xl font-black mb-2">اربط حسابك</h2>
                        <p class="text-slate-400 text-sm">أدخل الآي دي (ID) الخاص بك لتوجيه الجواهر إليه</p>
                    </div>

                    <div class="space-y-6">
                        <div class="relative group">
                            <div class="absolute -inset-0.5 bg-gradient-to-r from-yellow-500 to-orange-500 rounded-xl blur opacity-30 group-hover:opacity-60 transition duration-500"></div>
                            <div class="relative bg-slate-900 rounded-xl p-1 flex items-center border border-slate-700">
                                <span class="pl-4 pr-3 text-slate-500"><i class="fa-regular fa-id-badge text-xl"></i></span>
                                <input type="text" id="player-id" placeholder="أدخل الـ ID الخاص بك هنا..." class="w-full bg-transparent text-white font-mono text-lg py-3 focus:outline-none placeholder-slate-600" autocomplete="off">
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-bold text-slate-300 mb-3">اختر نظام التشغيل الخاص بك:</label>
                            <div class="grid grid-cols-3 gap-4">
                                <div class="selectable-card platform-card selected border border-slate-700 rounded-xl p-4 flex flex-col items-center gap-2 cursor-pointer bg-slate-800/50" onclick="selectPlatform(this, 'Android')">
                                    <i class="fa-brands fa-android text-3xl text-emerald-500"></i>
                                    <span class="text-xs font-bold">Android</span>
                                </div>
                                <div class="selectable-card platform-card border border-slate-700 rounded-xl p-4 flex flex-col items-center gap-2 cursor-pointer bg-slate-800/50" onclick="selectPlatform(this, 'iOS')">
                                    <i class="fa-brands fa-apple text-3xl text-white"></i>
                                    <span class="text-xs font-bold">iOS / iPhone</span>
                                </div>
                                <div class="selectable-card platform-card border border-slate-700 rounded-xl p-4 flex flex-col items-center gap-2 cursor-pointer bg-slate-800/50" onclick="selectPlatform(this, 'PC')">
                                    <i class="fa-solid fa-display text-3xl text-blue-400"></i>
                                    <span class="text-xs font-bold">PC / محاكي</span>
                                </div>
                            </div>
                        </div>
                    </div>

                    <button onclick="goToStep2()" class="w-full bg-gradient-to-r from-yellow-400 to-yellow-600 hover:from-yellow-300 hover:to-yellow-500 text-slate-900 font-black text-lg py-4 rounded-xl shadow-lg box-glow-gold transition-all transform active:scale-95 flex justify-center items-center gap-3">
                        التالي <i class="fa-solid fa-arrow-left"></i>
                    </button>
                </div>

                <!-- الخطوة 2: اختيار الموارد -->
                <div id="step-2" class="space-y-8 hidden">
                    <div class="text-center">
                        <h2 class="text-2xl md:text-3xl font-black mb-2">تحديد الموارد</h2>
                        <p class="text-slate-400 text-sm">الحساب: <span id="display-id" class="text-yellow-400 font-mono font-bold"></span></p>
                    </div>

                    <div class="space-y-6">
                        <!-- الجواهر -->
                        <div>
                            <label class="flex items-center gap-2 text-cyan-400 font-bold mb-3">
                                <i class="fa-solid fa-gem"></i> كمية الجواهر
                            </label>
                            <div class="grid grid-cols-2 gap-3">
                                <div class="selectable-card diamond-card border border-slate-700 rounded-xl p-4 text-center cursor-pointer relative overflow-hidden" onclick="selectResource('diamond', this, 1000)">
                                    <i class="fa-solid fa-gem text-cyan-400 text-3xl mb-2"></i>
                                    <div class="text-2xl font-black text-white">1,000</div>
                                </div>
                                <div class="selectable-card diamond-card selected border border-yellow-500 rounded-xl p-4 text-center cursor-pointer relative overflow-hidden bg-yellow-500/10" onclick="selectResource('diamond', this, 5600)">
                                    <div class="absolute top-0 right-0 bg-red-500 text-white text-[10px] font-bold px-2 py-1 rounded-bl-lg">الأكثر طلباً</div>
                                    <i class="fa-solid fa-gem text-cyan-400 text-3xl mb-2 glow-cyan"></i>
                                    <div class="text-2xl font-black text-white">5,600</div>
                                </div>
                                <div class="selectable-card diamond-card border border-slate-700 rounded-xl p-4 text-center cursor-pointer relative overflow-hidden" onclick="selectResource('diamond', this, 10000)">
                                    <i class="fa-solid fa-gem text-cyan-400 text-3xl mb-2"></i>
                                    <div class="text-2xl font-black text-white">10,000</div>
                                </div>
                                <div class="selectable-card diamond-card border border-slate-700 rounded-xl p-4 text-center cursor-pointer relative overflow-hidden" onclick="selectResource('diamond', this, 50000)">
                                    <div class="absolute top-0 right-0 bg-purple-500 text-white text-[10px] font-bold px-2 py-1 rounded-bl-lg">VIP</div>
                                    <i class="fa-solid fa-gem text-cyan-400 text-3xl mb-2"></i>
                                    <div class="text-2xl font-black text-white">50,000</div>
                                </div>
                            </div>
                        </div>

                        <!-- الكوينز -->
                        <div>
                            <label class="flex items-center gap-2 text-yellow-400 font-bold mb-3">
                                <i class="fa-solid fa-coins"></i> كمية الكوينز (الذهب)
                            </label>
                            <div class="grid grid-cols-3 gap-2">
                                <div class="selectable-card coin-card border border-slate-700 rounded-lg p-2 text-center cursor-pointer" onclick="selectResource('coin', this, 10000)">
                                    <div class="text-sm font-bold text-white">10,000</div>
                                </div>
                                <div class="selectable-card coin-card selected border border-yellow-500 bg-yellow-500/10 rounded-lg p-2 text-center cursor-pointer" onclick="selectResource('coin', this, 50000)">
                                    <div class="text-sm font-bold text-white">50,000</div>
                                </div>
                                <div class="selectable-card coin-card border border-slate-700 rounded-lg p-2 text-center cursor-pointer" onclick="selectResource('coin', this, 100000)">
                                    <div class="text-sm font-bold text-white">100,000</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="flex gap-4">
                        <button onclick="backToStep1()" class="w-1/3 bg-slate-800 hover:bg-slate-700 text-white font-bold py-4 rounded-xl transition-colors">رجوع</button>
                        <button onclick="goToStep3()" class="w-2/3 bg-gradient-to-r from-emerald-400 to-emerald-600 hover:from-emerald-300 hover:to-emerald-500 text-slate-900 font-black text-lg py-4 rounded-xl shadow-lg transition-all transform active:scale-95 flex justify-center items-center gap-3">
                            بدء الشحن <i class="fa-solid fa-bolt"></i>
                        </button>
                    </div>
                </div>

                <!-- الخطوة 3: المعالجة وواجهة الأوامر -->
                <div id="step-3" class="space-y-6 hidden">
                    <div class="text-center mb-6">
                        <h2 class="text-2xl font-black text-cyan-400 animate-pulse">جاري الاتصال بقاعدة البيانات...</h2>
                        <p class="text-slate-400 text-sm">الرجاء عدم إغلاق هذه الصفحة</p>
                    </div>

                    <!-- Terminal محاكي -->
                    <div class="bg-[#050505] rounded-xl p-4 border border-slate-800 shadow-inner h-64 flex flex-col relative overflow-hidden">
                        <!-- تأثير scanline -->
                        <div class="absolute inset-0 bg-[linear-gradient(rgba(18,16,16,0)_50%,rgba(0,0,0,0.25)_50%),linear-gradient(90deg,rgba(255,0,0,0.06),rgba(0,255,0,0.02),rgba(0,0,255,0.06))] bg-[length:100%_4px,3px_100%] pointer-events-none opacity-50"></div>
                        
                        <div id="terminal-content" class="text-[11px] md:text-xs font-mono leading-relaxed flex-grow overflow-y-auto space-y-1 pb-4">
                            <!-- الأوامر ستضاف هنا عبر الجافاسكريبت -->
                        </div>
                    </div>

                    <!-- شريط التقدم -->
                    <div class="space-y-2 mt-4">
                        <div class="flex justify-between text-xs font-bold">
                            <span class="text-slate-400" id="progress-text">تهيئة السيرفر...</span>
                            <span class="text-yellow-400" id="progress-percentage">0%</span>
                        </div>
                        <div class="w-full bg-slate-800 rounded-full h-2">
                            <div class="bg-gradient-to-r from-yellow-400 via-emerald-400 to-cyan-400 h-2 rounded-full transition-all duration-300 ease-out" id="progress-bar" style="width: 0%"></div>
                        </div>
                    </div>

                    <!-- التحقق البشري (يظهر في النهاية) -->
                    <div id="human-verification" class="hidden mt-6 p-6 border-2 border-red-500 rounded-xl bg-red-500/10 text-center space-y-4">
                        <div class="text-red-500 text-4xl mb-2"><i class="fa-solid fa-shield-halved"></i></div>
                        <h3 class="text-xl font-black text-white">مطلوب التحقق البشري!</h3>
                        <p class="text-sm text-slate-300">
                            اكتشف نظام الحماية الخاص بنا نشاطاً غير معتاد. لإرسال <span class="text-cyan-400 font-bold" id="final-gems">5600</span> جوهرة إلى الحساب <span class="text-yellow-400 font-mono" id="final-id"></span>، يرجى إثبات أنك لست روبوت.
                        </p>
                        <button onclick="verifyHuman()" class="w-full bg-red-500 hover:bg-red-600 text-white font-black text-lg py-4 rounded-xl shadow-lg transition-all transform active:scale-95 uppercase tracking-wide">
                            اضغط هنا للتحقق الآن
                        </button>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="text-center py-6 text-slate-500 text-xs">
        <p>&copy; 2026 محاكاة شحن الجواهر - للأغراض الترفيهية فقط. ليس موقعاً رسمياً.</p>
    </footer>

    <!-- المنطق البرمجي (JavaScript) -->
    <script>
        // المتغيرات لحفظ بيانات المستخدم
        let userData = {
            id: '',
            platform: 'Android',
            diamonds: 5600,
            coins: 50000
        };

        // دالة اختيار المنصة
        function selectPlatform(element, platform) {
            document.querySelectorAll('.platform-card').forEach(card => card.classList.remove('selected', 'border-yellow-500', 'bg-yellow-500/10', 'border-slate-700', 'bg-slate-800/50'));
            document.querySelectorAll('.platform-card').forEach(card => card.classList.add('border-slate-700', 'bg-slate-800/50'));
            
            element.classList.remove('border-slate-700', 'bg-slate-800/50');
            element.classList.add('selected', 'border-yellow-500', 'bg-yellow-500/10');
            userData.platform = platform;
        }

        // دالة اختيار الموارد
        function selectResource(type, element, amount) {
            const className = type === 'diamond' ? '.diamond-card' : '.coin-card';
            document.querySelectorAll(className).forEach(card => card.classList.remove('selected', 'border-yellow-500', 'bg-yellow-500/10', 'border-slate-700'));
            document.querySelectorAll(className).forEach(card => card.classList.add('border-slate-700'));
            
            element.classList.remove('border-slate-700');
            element.classList.add('selected', 'border-yellow-500', 'bg-yellow-500/10');
            
            if (type === 'diamond') userData.diamonds = amount;
            else userData.coins = amount;
        }

        // الانتقال للخطوة 2
        function goToStep2() {
            const idInput = document.getElementById('player-id').value.trim();
            if (idInput.length < 5) {
                alert('يرجى إدخال ID صحيح (أكثر من 5 أرقام).');
                return;
            }
            userData.id = idInput;
            document.getElementById('display-id').innerText = userData.id;

            document.getElementById('step-1').classList.add('hidden');
            document.getElementById('step-2').classList.remove('hidden');
            
            // تحديث شريط التقدم
            document.getElementById('progress-line').style.width = '50%';
            updateIndicator(2);
        }

        // الرجوع للخطوة 1
        function backToStep1() {
            document.getElementById('step-2').classList.add('hidden');
            document.getElementById('step-1').classList.remove('hidden');
            document.getElementById('progress-line').style.width = '0%';
            resetIndicator(2);
        }

        // الانتقال للخطوة 3 وبدء المحاكاة
        function goToStep3() {
            document.getElementById('step-2').classList.add('hidden');
            document.getElementById('step-3').classList.remove('hidden');
            document.getElementById('progress-line').style.width = '100%';
            updateIndicator(3);

            document.getElementById('final-id').innerText = userData.id;
            document.getElementById('final-gems').innerText = userData.diamonds.toLocaleString();

            startTerminalSimulation();
        }

        // تحديث شكل الأرقام في أعلى الخطوات
        function updateIndicator(step) {
            const ind = document.getElementById(`ind-${step}`);
            ind.classList.remove('opacity-50');
            const circle = ind.querySelector('div');
            const text = ind.querySelector('span');
            
            circle.classList.remove('bg-slate-800', 'text-slate-400');
            circle.classList.add('bg-yellow-500', 'text-slate-900', 'shadow-lg');
            
            text.classList.remove('text-slate-400');
            text.classList.add('text-yellow-500');
        }

        function resetIndicator(step) {
            const ind = document.getElementById(`ind-${step}`);
            ind.classList.add('opacity-50');
            const circle = ind.querySelector('div');
            const text = ind.querySelector('span');
            
            circle.classList.remove('bg-yellow-500', 'text-slate-900', 'shadow-lg');
            circle.classList.add('bg-slate-800', 'text-slate-400');
            
            text.classList.remove('text-yellow-500');
            text.classList.add('text-slate-400');
        }

        // محاكاة واجهة الأوامر (Terminal)
        async function startTerminalSimulation() {
            const term = document.getElementById('terminal-content');
            term.innerHTML = '';
            
            const logs = [
                { text: `[SYSTEM] تهيئة الاتصال بخوادم Garena API v4...`, delay: 800, color: 'text-slate-300' },
                { text: `[INFO] تم إنشاء جلسة آمنة (SSL/TLS 1.3).`, delay: 500, color: 'text-emerald-400' },
                { text: `[SEARCH] البحث عن المعرف: ${userData.id} على منصة ${userData.platform}...`, delay: 1200, color: 'text-yellow-400', progress: 20 },
                { text: `[SUCCESS] تم العثور على الحساب. استرداد بيانات اللاعب...`, delay: 800, color: 'text-emerald-400', progress: 35 },
                { text: `[INJECT] إعداد حزمة البيانات: ${userData.diamonds} Diamonds, ${userData.coins} Coins`, delay: 1500, color: 'text-cyan-400', progress: 50 },
                { text: `[PACKET] جاري تجاوز جدار الحماية (Firewall Bypass)...`, delay: 2000, color: 'text-red-400', progress: 65 },
                { text: `[SUCCESS] تم تجاوز الحماية بنجاح.`, delay: 500, color: 'text-emerald-400', progress: 75 },
                { text: `[TRANSFER] يتم الآن إرسال الموارد إلى الحساب...`, delay: 1800, color: 'text-yellow-400', progress: 90 },
                { text: `[WARN] تم اكتشاف نشاط غير معتاد من قبل خادم اللعبة (Error 403).`, delay: 1000, color: 'text-red-500', progress: 95 },
                { text: `[SYSTEM] معلق: يرجى إكمال التحقق البشري (Anti-Bot Verification).`, delay: 500, color: 'text-red-500 font-bold', progress: 100 }
            ];

            for (let i = 0; i < logs.length; i++) {
                await new Promise(r => setTimeout(r, logs[i].delay));
                
                const line = document.createElement('div');
                line.className = `${logs[i].color} mb-1`;
                line.innerText = `> ${logs[i].text}`;
                term.appendChild(line);
                
                // تمرير الشاشة للأسفل تلقائياً
                term.scrollTop = term.scrollHeight;

                // تحديث شريط التقدم
                if(logs[i].progress) {
                    document.getElementById('progress-bar').style.width = `${logs[i].progress}%`;
                    document.getElementById('progress-percentage').innerText = `${logs[i].progress}%`;
                    if(logs[i].progress < 100) {
                        document.getElementById('progress-text').innerText = logs[i].text.replace(/\[.*?\] /, '').substring(0, 25) + '...';
                    } else {
                        document.getElementById('progress-text').innerText = "مطلوب إجراء بشري";
                        document.getElementById('human-verification').classList.remove('hidden');
                    }
                }
            }
        }

        // دالة زر التحقق النهائي (مقلب)
        function verifyHuman() {
            alert('هههه! وقعت في الفخ. \nهذا الموقع عبارة عن مقلب (Prank) لتري أصدقائك أنك تستطيع تهكير اللعبة. \nلا توجد مواقع حقيقية تعطي جواهر مجانية، احذر من الاحتيال على الإنترنت!');
            location.reload();
        }

        // نظام الإشعارات الوهمية المباشرة (Toasts)
        const fakeUsers = ['Ahmed_YT', 'Sniper99', 'Ali_Pro', 'Killer_DZ', 'FF_Legend', 'Maro_King', 'Ninja_007', 'Dark_Soul'];
        const fakeGems = [1000, 5600, 10000, 50000];

        function createToast() {
            const user = fakeUsers[Math.floor(Math.random() * fakeUsers.length)];
            const gems = fakeGems[Math.floor(Math.random() * fakeGems.length)];
            
            const toast = document.createElement('div');
            toast.className = 'toast-notification bg-slate-900/90 border border-slate-700 rounded-lg p-3 shadow-xl flex items-center gap-3 backdrop-blur-sm w-64';
            toast.innerHTML = `
                <div class="w-8 h-8 rounded-full bg-emerald-500/20 flex items-center justify-center text-emerald-400">
                    <i class="fa-solid fa-check"></i>
                </div>
                <div class="flex-1">
                    <p class="text-[10px] text-slate-400">تم الشحن بنجاح</p>
                    <p class="text-xs font-bold text-white">${user}</p>
                </div>
                <div class="text-cyan-400 text-xs font-black flex items-center gap-1">
                    +${gems.toLocaleString()} <i class="fa-solid fa-gem text-[10px]"></i>
                </div>
            `;
            
            const container = document.getElementById('toast-container');
            container.appendChild(toast);
            
            // إزالة الإشعار بعد 4 ثواني
            setTimeout(() => {
                toast.style.animation = 'slideIn 0.5s ease-out reverse forwards';
                setTimeout(() => toast.remove(), 500);
            }, 4000);
        }

        // تشغيل الإشعارات العشوائية
        setInterval(() => {
            if (Math.random() > 0.4) { // فرصة 60% لظهور إشعار كل 5 ثواني
                createToast();
            }
        }, 5000);

        // تحديث رقم المستخدمين النشطين
        setInterval(() => {
            const activeUsersEl = document.getElementById('active-users');
            let currentUsers = parseInt(activeUsersEl.innerText.replace(',', ''));
            let diff = Math.floor(Math.random() * 11) - 5; // بين -5 و +5
            currentUsers += diff;
            activeUsersEl.innerText = currentUsers.toLocaleString();
        }, 3000);

    </script>
</body>
</html>


