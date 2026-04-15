# 🚀 نشر الموقع على GitHub Pages

## 📋 الخطوات:

### 1. إنشاء ملف `index.html`
انسخ الكود أدناه وضعه في ملف جديد باسم `index.html` في مجلد المشروع على GitHub

### 2. رفع الملف إلى GitHub
```bash
git add index.html
git commit -m "Add portfolio website"
git push origin main
```

### 3. تفعيل GitHub Pages
- اذهب إلى Settings → Pages
- اختر Branch: `main` 
- اضغط Save
- سيظهر رابط موقعك: `https://username.github.io/repository-name/`

---

## 📄 ملف index.html الكامل:

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>المتخصص | خبير أتمتة n8n ومحاسب مالي</title>
    <meta name="description" content="أساعد الشركات على توفير الوقت والمال من خلال ربط الأنظمة وأتمتة المهام المحاسبية المعقدة باستخدام n8n">
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&display=swap" rel="stylesheet">
    
    <!-- Lucide Icons CDN -->
    <script src="https://unpkg.com/lucide@latest"></script>
    
    <style>
        * {
            font-family: 'Cairo', sans-serif;
        }
        html {
            scroll-behavior: smooth;
        }
        .nav-link {
            position: relative;
            transition: all 0.3s ease;
        }
        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            right: 0;
            height: 2px;
            background: #2563eb;
            border-radius: 9999px;
            transform: scaleX(0);
            transition: transform 0.3s ease;
        }
        .nav-link:hover::after,
        .nav-link.active::after {
            transform: scaleX(1);
        }
    </style>
</head>
<body class="bg-gray-900 text-white antialiased">

    <!-- Navigation -->
    <nav id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 py-6">
        <div class="container mx-auto px-6 flex items-center justify-between">
            <div class="text-xl font-bold tracking-tight">
                <span class="text-blue-500">المتخصص</span>
            </div>
            
            <div class="hidden md:flex items-center space-x-8 space-x-reverse">
                <a href="#about" class="nav-link text-gray-300 hover:text-white font-bold">من أنا</a>
                <a href="#skills" class="nav-link text-gray-300 hover:text-white font-bold">المهارات</a>
                <a href="#services" class="nav-link text-gray-300 hover:text-white font-bold">الخدمات</a>
                <a href="#projects" class="nav-link text-gray-300 hover:text-white font-bold">المشاريع</a>
                <a href="#contact" class="nav-link text-gray-300 hover:text-white font-bold">اتصل بي</a>
            </div>

            <button id="mobile-menu-btn" class="md:hidden text-white">
                <i data-lucide="menu" class="w-6 h-6"></i>
            </button>
        </div>

        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-gray-900 border-t border-gray-800 p-6">
            <div class="flex flex-col space-y-4">
                <a href="#about" class="text-gray-300 hover:text-white font-bold">من أنا</a>
                <a href="#skills" class="text-gray-300 hover:text-white font-bold">المهارات</a>
                <a href="#services" class="text-gray-300 hover:text-white font-bold">الخدمات</a>
                <a href="#projects" class="text-gray-300 hover:text-white font-bold">المشاريع</a>
                <a href="#contact" class="text-gray-300 hover:text-white font-bold">اتصل بي</a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="pt-32 pb-20 overflow-hidden">
        <div class="container mx-auto px-6 grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
                <div class="inline-flex items-center space-x-2 space-x-reverse px-4 py-2 rounded-full bg-blue-900/30 text-blue-400 text-sm font-medium">
                    <i data-lucide="workflow" class="w-4 h-4"></i>
                    <span>متاح لمشاريع جديدة</span>
                </div>
                <h1 class="text-5xl lg:text-7xl font-extrabold leading-tight">
                    أهلاً بك، أنا المتخصص في أتمتة العمليات
                </h1>
                <p class="text-xl text-gray-300 max-w-lg leading-relaxed">
                    أساعد الشركات على توفير الوقت والمال من خلال ربط الأنظمة وأتمتة المهام المحاسبية المعقدة باستخدام n8n.
                </p>
                <div class="flex flex-col sm:flex-row gap-4">
                    <a href="#projects" class="px-8 py-4 rounded-xl bg-blue-600 text-white font-bold text-center transition-all hover:shadow-lg hover:-translate-y-1">
                        شاهد المشاريع
                    </a>
                    <a href="#contact" class="px-8 py-4 rounded-xl border border-gray-700 hover:bg-gray-800 font-bold text-center transition-all">
                        تواصل معي
                    </a>
                </div>
            </div>
            <div class="relative group">
                <div class="absolute -inset-4 rounded-3xl bg-blue-600 opacity-20 blur-2xl transition-all group-hover:opacity-30"></div>
                <div class="relative aspect-square rounded-full overflow-hidden bg-gray-800 border-4 border-gray-700 shadow-2xl">
                    <img src="https://raw.createusercontent.com/f420f4a4-1144-4eda-8009-e5186c56e0ae/" alt="المتخصص" class="w-full h-full object-cover">
                </div>
            </div>
        </div>
    </section>

    <!-- Stats Section -->
    <section class="py-12 bg-gray-800">
        <div class="container mx-auto px-6">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
                <div class="text-center space-y-2">
                    <div class="text-3xl font-bold text-blue-500">50+</div>
                    <div class="text-sm text-gray-400 font-medium uppercase tracking-wider">مشروع مكتمل</div>
                </div>
                <div class="text-center space-y-2">
                    <div class="text-3xl font-bold text-blue-500">30+</div>
                    <div class="text-sm text-gray-400 font-medium uppercase tracking-wider">عميل راضٍ</div>
                </div>
                <div class="text-center space-y-2">
                    <div class="text-3xl font-bold text-blue-500">5+</div>
                    <div class="text-sm text-gray-400 font-medium uppercase tracking-wider">سنوات خبرة</div>
                </div>
                <div class="text-center space-y-2">
                    <div class="text-3xl font-bold text-blue-500">100%</div>
                    <div class="text-sm text-gray-400 font-medium uppercase tracking-wider">معدل النجاح</div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-24">
        <div class="container mx-auto px-6 grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
                <h2 class="text-4xl font-bold">عن خبرتي ومنهجي</h2>
                <div class="prose prose-lg text-gray-300 leading-relaxed">
                    <p>أنا متخصص في تصميم وتطوير حلول الأتمتة الذكية باستخدام n8n، مع خبرة عميقة في المحاسبة والأنظمة المالية.</p>
                    <p>أساعد الشركات على تحسين كفاءتها من خلال ربط الأنظمة المختلفة وأتمتة العمليات المتكررة، مما يوفر الوقت ويقلل الأخطاء البشرية.</p>
                </div>
                <div class="grid grid-cols-2 gap-4 pt-6">
                    <div class="p-4 rounded-xl bg-gray-800 border border-gray-700">
                        <i data-lucide="workflow" class="w-6 h-6 mb-2 text-blue-400"></i>
                        <h4 class="font-bold text-sm">أتمتة ذكية</h4>
                        <p class="text-xs text-gray-400">تحويل العمليات اليدوية إلى آلية</p>
                    </div>
                    <div class="p-4 rounded-xl bg-gray-800 border border-gray-700">
                        <i data-lucide="calculator" class="w-6 h-6 mb-2 text-emerald-400"></i>
                        <h4 class="font-bold text-sm">دقة محاسبية</h4>
                        <p class="text-xs text-gray-400">أنظمة مالية متكاملة وموثوقة</p>
                    </div>
                </div>
            </div>
            <div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl aspect-[4/3]">
                    <img src="https://raw.createusercontent.com/509e8319-20d5-4785-a935-31a9353c1684/" alt="About" class="w-full h-full object-cover">
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-24 bg-gray-800">
        <div class="container mx-auto px-6">
            <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
                <h2 class="text-4xl font-bold">مهاراتي التقنية</h2>
                <p class="text-gray-400 italic">مزيج فريد من الخبرة في البرمجة والأتمتة مع الفهم العميق للمحاسبة والبيانات</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Automation -->
                <div class="space-y-6">
                    <h3 class="text-xl font-bold px-4 border-r-4 border-blue-600">الأتمتة والربط</h3>
                    <div class="space-y-4">
                        <div class="bg-gray-900 border border-gray-700 p-4 rounded-xl shadow-sm hover:scale-105 transition-transform">
                            <div class="flex items-center gap-4">
                                <div class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center">
                                    <i data-lucide="workflow" class="w-5 h-5 text-blue-500"></i>
                                </div>
                                <div class="flex-1">
                                    <div class="font-bold text-sm flex items-center justify-between">
                                        <span>n8n</span>
                                        <span class="text-xs text-gray-500">95%</span>
                                    </div>
                                    <div class="w-full h-1.5 bg-gray-800 rounded-full mt-2">
                                        <div class="h-full bg-blue-600 rounded-full" style="width: 95%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                        
                        <div class="bg-gray-900 border border-gray-700 p-4 rounded-xl shadow-sm hover:scale-105 transition-transform">
                            <div class="flex items-center gap-4">
                                <div class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center">
                                    <i data-lucide="code" class="w-5 h-5 text-blue-500"></i>
                                </div>
                                <div class="flex-1">
                                    <div class="font-bold text-sm flex items-center justify-between">
                                        <span>API Integration</span>
                                        <span class="text-xs text-gray-500">90%</span>
                                    </div>
                                    <div class="w-full h-1.5 bg-gray-800 rounded-full mt-2">
                                        <div class="h-full bg-blue-600 rounded-full" style="width: 90%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Accounting -->
                <div class="space-y-6">
                    <h3 class="text-xl font-bold px-4 border-r-4 border-blue-600">المحاسبة والمالية</h3>
                    <div class="space-y-4">
                        <div class="bg-gray-900 border border-gray-700 p-4 rounded-xl shadow-sm hover:scale-105 transition-transform">
                            <div class="flex items-center gap-4">
                                <div class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center">
                                    <i data-lucide="calculator" class="w-5 h-5 text-blue-500"></i>
                                </div>
                                <div class="flex-1">
                                    <div class="font-bold text-sm flex items-center justify-between">
                                        <span>Financial Analysis</span>
                                        <span class="text-xs text-gray-500">88%</span>
                                    </div>
                                    <div class="w-full h-1.5 bg-gray-800 rounded-full mt-2">
                                        <div class="h-full bg-blue-600 rounded-full" style="width: 88%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Tools -->
                <div class="space-y-6">
                    <h3 class="text-xl font-bold px-4 border-r-4 border-blue-600">الأدوات والبيانات</h3>
                    <div class="space-y-4">
                        <div class="bg-gray-900 border border-gray-700 p-4 rounded-xl shadow-sm hover:scale-105 transition-transform">
                            <div class="flex items-center gap-4">
                                <div class="w-10 h-10 rounded-lg bg-gray-800 flex items-center justify-center">
                                    <i data-lucide="bar-chart" class="w-5 h-5 text-blue-500"></i>
                                </div>
                                <div class="flex-1">
                                    <div class="font-bold text-sm flex items-center justify-between">
                                        <span>Excel & Data Analysis</span>
                                        <span class="text-xs text-gray-500">92%</span>
                                    </div>
                                    <div class="w-full h-1.5 bg-gray-800 rounded-full mt-2">
                                        <div class="h-full bg-blue-600 rounded-full" style="width: 92%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services" class="py-24">
        <div class="container mx-auto px-6">
            <div class="text-center max-w-2xl mx-auto mb-16">
                <h2 class="text-4xl font-bold mb-4">خدماتي المتخصصة</h2>
                <p class="text-gray-400">حلول مخصصة لرفع كفاءة أعمالك وتقليل الأخطاء البشرية</p>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Service 1 -->
                <div class="p-8 rounded-2xl bg-gray-800 border border-gray-700 hover:shadow-xl transition-all group">
                    <div class="w-14 h-14 rounded-2xl bg-gray-900 flex items-center justify-center mb-6 group-hover:bg-blue-600 transition-colors">
                        <i data-lucide="workflow" class="w-7 h-7 text-blue-400 group-hover:text-white transition-colors"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">أتمتة العمليات</h3>
                    <p class="text-gray-300 text-sm leading-relaxed mb-6">
                        تصميم وتنفيذ workflows ذكية باستخدام n8n لأتمتة المهام المتكررة وربط الأنظمة المختلفة.
                    </p>
                    <div class="text-xs font-bold uppercase tracking-widest text-gray-500 group-hover:text-blue-400 transition-colors">
                        الفائدة الرئيسية
                    </div>
                    <p class="text-sm font-medium text-gray-200">توفير 70% من الوقت المستهلك في المهام اليدوية</p>
                </div>

                <!-- Service 2 -->
                <div class="p-8 rounded-2xl bg-gray-800 border border-gray-700 hover:shadow-xl transition-all group">
                    <div class="w-14 h-14 rounded-2xl bg-gray-900 flex items-center justify-center mb-6 group-hover:bg-blue-600 transition-colors">
                        <i data-lucide="calculator" class="w-7 h-7 text-blue-400 group-hover:text-white transition-colors"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">الاستشارات المحاسبية</h3>
                    <p class="text-gray-300 text-sm leading-relaxed mb-6">
                        تقديم استشارات مالية متخصصة وتطوير أنظمة محاسبية دقيقة ومتوافقة مع المعايير.
                    </p>
                    <div class="text-xs font-bold uppercase tracking-widest text-gray-500 group-hover:text-blue-400 transition-colors">
                        الفائدة الرئيسية
                    </div>
                    <p class="text-sm font-medium text-gray-200">دقة مالية 99.9% والتزام كامل بالمعايير</p>
                </div>

                <!-- Service 3 -->
                <div class="p-8 rounded-2xl bg-gray-800 border border-gray-700 hover:shadow-xl transition-all group">
                    <div class="w-14 h-14 rounded-2xl bg-gray-900 flex items-center justify-center mb-6 group-hover:bg-blue-600 transition-colors">
                        <i data-lucide="code" class="w-7 h-7 text-blue-400 group-hover:text-white transition-colors"></i>
                    </div>
                    <h3 class="text-xl font-bold mb-4">ربط الأنظمة</h3>
                    <p class="text-gray-300 text-sm leading-relaxed mb-6">
                        دمج الأنظمة المختلفة (CRM, ERP, Accounting) وتدفق البيانات بشكل سلس.
                    </p>
                    <div class="text-xs font-bold uppercase tracking-widest text-gray-500 group-hover:text-blue-400 transition-colors">
                        الفائدة الرئيسية
                    </div>
                    <p class="text-sm font-medium text-gray-200">تكامل كامل بين الأنظمة بدون أخطاء</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section id="projects" class="py-24 bg-gray-900">
        <div class="container mx-auto px-6">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-6">
                <div class="space-y-4">
                    <h2 class="text-4xl font-bold">أعمال مختارة</h2>
                    <p class="text-gray-400 max-w-lg">نماذج واقعية لحلول قمت بتنفيذها وحققت نتائج ملموسة للعملاء</p>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                <!-- Project Example 1 -->
                <div class="group">
                    <div class="relative aspect-video rounded-3xl overflow-hidden mb-6 bg-gray-800">
                        <div class="w-full h-full bg-gradient-to-br from-blue-600 to-purple-600 opacity-60"></div>
                        <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent flex items-end p-8">
                            <div>
                                <div class="flex gap-2 mb-3 flex-wrap">
                                    <span class="px-3 py-1 bg-white/10 backdrop-blur-md rounded-full text-xs font-medium">n8n</span>
                                    <span class="px-3 py-1 bg-white/10 backdrop-blur-md rounded-full text-xs font-medium">API</span>
                                </div>
                                <h3 class="text-2xl font-bold mb-3">نظام أتمتة محاسبي متكامل</h3>
                            </div>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                        <div>
                            <h4 class="text-xs font-bold text-gray-500 uppercase mb-2">التحدي</h4>
                            <p class="text-sm text-gray-300">معالجة يدوية للفواتير تستغرق ساعات يومياً</p>
                        </div>
                        <div>
                            <h4 class="text-xs font-bold text-gray-500 uppercase mb-2">النتيجة</h4>
                            <p class="text-sm text-gray-300">توفير 15 ساعة أسبوعياً وتقليل الأخطاء بنسبة 95%</p>
                        </div>
                    </div>
                </div>

                <!-- Project Example 2 -->
                <div class="group">
                    <div class="relative aspect-video rounded-3xl overflow-hidden mb-6 bg-gray-800">
                        <div class="w-full h-full bg-gradient-to-br from-green-600 to-blue-600 opacity-60"></div>
                        <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent flex items-end p-8">
                            <div>
                                <div class="flex gap-2 mb-3 flex-wrap">
                                    <span class="px-3 py-1 bg-white/10 backdrop-blur-md rounded-full text-xs font-medium">Automation</span>
                                    <span class="px-3 py-1 bg-white/10 backdrop-blur-md rounded-full text-xs font-medium">Excel</span>
                                </div>
                                <h3 class="text-2xl font-bold mb-3">ربط CRM مع نظام المحاسبة</h3>
                            </div>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                        <div>
                            <h4 class="text-xs font-bold text-gray-500 uppercase mb-2">التحدي</h4>
                            <p class="text-sm text-gray-300">بيانات مكررة وعدم تزامن بين الأنظمة</p>
                        </div>
                        <div>
                            <h4 class="text-xs font-bold text-gray-500 uppercase mb-2">النتيجة</h4>
                            <p class="text-sm text-gray-300">تكامل فوري وتحديثات تلقائية بنسبة 100%</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-24">
        <div class="container mx-auto px-6">
            <div class="max-w-5xl mx-auto bg-gray-800 rounded-3xl overflow-hidden flex flex-col lg:flex-row shadow-2xl">
                <div class="lg:w-1/2 p-12 bg-blue-600 text-white space-y-8">
                    <h2 class="text-4xl font-bold">دعنا نتحدث عن مشروعك التالي</h2>
                    <p class="text-blue-100 leading-relaxed">
                        أنا متاح دائماً لمناقشة حلول الأتمتة المبتكرة أو احتياجات المحاسبة المتخصصة. اترك رسالتك وسأرد عليك خلال 24 ساعة.
                    </p>

                    <div class="space-y-6 pt-6">
                        <div class="flex items-center gap-4">
                            <div class="w-12 h-12 rounded-full bg-white/10 flex items-center justify-center">
                                <i data-lucide="mail" class="w-6 h-6"></i>
                            </div>
                            <div>
                                <div class="text-xs text-blue-100 uppercase font-bold">البريد الإلكتروني</div>
                                <div class="font-medium">contact@example.com</div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="lg:w-1/2 p-12 bg-white">
                    <form id="contact-form" class="space-y-6">
                        <div class="space-y-2">
                            <label class="text-xs font-bold text-gray-400 uppercase">الاسم الكامل *</label>
                            <input name="name" required class="w-full border-b border-gray-200 py-2 outline-none focus:border-blue-600 transition-colors" placeholder="اكتب اسمك هنا...">
                        </div>
                        <div class="space-y-2">
                            <label class="text-xs font-bold text-gray-400 uppercase">البريد الإلكتروني *</label>
                            <input name="email" type="email" required class="w-full border-b border-gray-200 py-2 outline-none focus:border-blue-600 transition-colors" placeholder="email@example.com">
                        </div>
                        <div class="space-y-2">
                            <label class="text-xs font-bold text-gray-400 uppercase">الموضوع</label>
                            <input name="subject" class="w-full border-b border-gray-200 py-2 outline-none focus:border-blue-600 transition-colors" placeholder="موضوع الرسالة (اختياري)">
                        </div>
                        <div class="space-y-2">
                            <label class="text-xs font-bold text-gray-400 uppercase">الرسالة *</label>
                            <textarea name="message" required rows="4" class="w-full border-b border-gray-200 py-2 outline-none focus:border-blue-600 transition-colors resize-none" placeholder="كيف يمكنني مساعدتك؟"></textarea>
                        </div>
                        <button type="submit" class="w-full py-4 bg-gray-900 hover:bg-black text-white font-bold rounded-xl hover:shadow-xl transition-all">
                            إرسال الرسالة
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12 border-t border-gray-800 bg-gray-900 text-center">
        <div class="container mx-auto px-6">
            <div class="text-2xl font-bold mb-6">
                <span class="text-blue-500">المتخصص</span>
            </div>
            <div class="flex justify-center gap-6 mb-8">
                <a href="#" class="w-10 h-10 rounded-full bg-gray-800 border border-gray-700 flex items-center justify-center hover:shadow-md transition-shadow">
                    <i data-lucide="github" class="w-5 h-5"></i>
                </a>
                <a href="#" class="w-10 h-10 rounded-full bg-gray-800 border border-gray-700 flex items-center justify-center hover:shadow-md transition-shadow">
                    <i data-lucide="linkedin" class="w-5 h-5"></i>
                </a>
                <a href="#" class="w-10 h-10 rounded-full bg-gray-800 border border-gray-700 flex items-center justify-center hover:shadow-md transition-shadow">
                    <i data-lucide="mail" class="w-5 h-5"></i>
                </a>
            </div>
            <p class="text-sm text-gray-500 mb-4">© 2026 المتخصص. جميع الحقوق محفوظة.</p>
            <p class="text-xs text-gray-600">مصمم ومطوّر بعناية باستخدام HTML و Tailwind CSS</p>
        </div>
    </footer>

    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // Mobile Menu Toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Navbar Scroll Effect
        const navbar = document.getElementById('navbar');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) {
                navbar.classList.add('bg-gray-900/95', 'backdrop-blur-md', 'border-b', 'border-gray-800', 'py-4');
                navbar.classList.remove('py-6');
            } else {
                navbar.classList.remove('bg-gray-900/95', 'backdrop-blur-md', 'border-b', 'border-gray-800', 'py-4');
                navbar.classList.add('py-6');
            }
        });

        // Active Section Highlighting
        const sections = document.querySelectorAll('section[id]');
        const navLinks = document.querySelectorAll('.nav-link');

        window.addEventListener('scroll', () => {
            let current = '';
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                const sectionHeight = section.clientHeight;
                if (scrollY >= (sectionTop - 200)) {
                    current = section.getAttribute('id');
                }
            });

            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${current}`) {
                    link.classList.add('active');
                }
            });
        });

        // Contact Form Handler
        const contactForm = document.getElementById('contact-form');
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            alert('شكراً لك! تم استلام رسالتك بنجاح. (ملاحظة: هذا نموذج تجريبي - للنسخة الحية، ستحتاج إلى إضافة backend)');
            contactForm.reset();
        });

        // Smooth Scroll for mobile menu links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                mobileMenu.classList.add('hidden');
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>
```

---

## ⚠️ ملاحظات مهمة:

### ✅ الميزات المتاحة في هذه النسخة:
- ✨ تصميم احترافي كامل
- 📱 متجاوب مع جميع الأجهزة
- 🎨 استخدام Tailwind CSS
- 🔄 تأثيرات حركية سلسة
- 📊 أقسام كاملة (Hero, About, Skills, Services, Projects, Contact)

### ❌ الميزات التي لن تعمل بدون Backend:
- 🗄️ **قاعدة البيانات**: البيانات ثابتة في الكود (لن يتم سحبها من قاعدة البيانات)
- 📧 **نموذج الاتصال**: لن يرسل رسائل فعلية (يحتاج backend)
- 🔐 **المصادقة**: لا يوجد نظام تسجيل دخول

---

## 🎯 للحصول على موقع كامل الوظائف:

استخدم رابط Anything الحالي الذي يعمل بكامل ميزاته:
```
https://48756cf4-7a35-4f38-8574-7906f54040dc.created.app
```

أو انقر على زر **"Publish"** في أعلى الصفحة للحصول على رابط مخصص.

---

## 📝 كيفية تعديل المحتوى:

1. افتح ملف `index.html`
2. ابحث عن النص الذي تريد تغييره
3. عدّل القيم مباشرة في الـ HTML
4. احفظ الملف وارفعه على GitHub

---

**تم إنشاء هذا الملف بواسطة Anything Platform** 🚀
