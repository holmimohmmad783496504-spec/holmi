<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>نظام إدارة البقالة المتكامل</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Cairo -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Cairo', 'sans-serif'],
                    },
                    colors: {
                        emerald: {
                            50: '#ecfdf5',
                            100: '#d1fae5',
                            500: '#10b981',
                            600: '#059669',
                            700: '#047857',
                            800: '#065f46',
                            900: '#064e3b',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background-color: #f3f4f6;
            -webkit-tap-highlight-color: transparent;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        @media print {
            body * {
                visibility: hidden;
            }
            #printable-invoice, #printable-invoice * {
                visibility: visible;
            }
            #printable-invoice {
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                box-shadow: none !important;
            }
            .no-print {
                display: none !important;
            }
        }
        .tab-content {
            display: none;
            animation: fadeIn 0.2s ease-in-out;
        }
        .tab-content.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(4px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="text-gray-800 min-h-screen flex flex-col md:flex-row pb-20 md:pb-0">

    <!-- القائمة الجانبية لسطح المكتب -->
    <aside class="hidden md:flex flex-col w-64 bg-emerald-900 text-white min-h-screen shrink-0 shadow-xl sticky top-0 h-screen">
        <div class="p-5 flex items-center gap-3 border-b border-emerald-800">
            <div class="w-11 h-11 rounded-xl bg-emerald-500 flex items-center justify-center text-white text-xl font-bold shadow-md">
                <i class="fa-solid fa-basket-shopping"></i>
            </div>
            <div>
                <h1 class="font-bold text-lg leading-tight">بقالة الخير</h1>
                <span id="sync-status-desktop" class="text-xs text-emerald-300 flex items-center gap-1 mt-0.5">
                    <i class="fa-solid fa-circle text-[8px] text-emerald-400 animate-pulse"></i> محفوظ على الهاتف
                </span>
            </div>
        </div>

        <nav class="flex-1 p-4 space-y-2 overflow-y-auto">
            <button onclick="switchTab('pos')" id="nav-desktop-pos" class="w-full flex items-center gap-3 px-4 py-3.5 rounded-xl font-semibold transition-all bg-emerald-600 text-white shadow-sm">
                <i class="fa-solid fa-cash-register w-6 text-center text-lg"></i>
                <span>نقطة البيع (كاشير)</span>
            </button>
            <button onclick="switchTab('inventory')" id="nav-desktop-inventory" class="w-full flex items-center gap-3 px-4 py-3.5 rounded-xl font-semibold transition-all text-emerald-100 hover:bg-emerald-800">
                <i class="fa-solid fa-boxes-stacked w-6 text-center text-lg"></i>
                <span>البضائع والمخزون</span>
            </button>
            <button onclick="switchTab('purchases')" id="nav-desktop-purchases" class="w-full flex items-center gap-3 px-4 py-3.5 rounded-xl font-semibold transition-all text-emerald-100 hover:bg-emerald-800">
                <i class="fa-solid fa-truck-ramp-box w-6 text-center text-lg"></i>
                <span>سجل المشتريات</span>
            </button>
            <button onclick="switchTab('invoices')" id="nav-desktop-invoices" class="w-full flex items-center gap-3 px-4 py-3.5 rounded-xl font-semibold transition-all text-emerald-100 hover:bg-emerald-800">
                <i class="fa-solid fa-file-invoice-dollar w-6 text-center text-lg"></i>
                <span>سجل الفواتير</span>
            </button>
            <button onclick="switchTab('reports')" id="nav-desktop-reports" class="w-full flex items-center gap-3 px-4 py-3.5 rounded-xl font-semibold transition-all text-emerald-100 hover:bg-emerald-800">
                <i class="fa-solid fa-chart-pie w-6 text-center text-lg"></i>
                <span>الجرد والأرباح</span>
            </button>
        </nav>

        <div class="p-4 border-t border-emerald-800 space-y-2 text-xs">
            <div class="flex items-center justify-between text-emerald-200 mb-2">
                <span>العملة:</span>
                <select id="currency-select" onchange="changeCurrency(this.value)" class="bg-emerald-800 text-white rounded-lg px-2 py-1 border border-emerald-700 outline-none">
                    <option value="ر.ي">ريال يمني (ر.ي)</option>
                    <option value="ر.س">ريال سعودي (ر.س)</option>
                    <option value="ج.م">جنيه مصري (ج.م)</option>
                    <option value="د.إ">درهم إماراتي (د.إ)</option>
                    <option value="$">دولار ($)</option>
                </select>
            </div>
            <button onclick="openBackupModal()" class="w-full py-2.5 px-3 bg-emerald-800 hover:bg-emerald-700 rounded-xl text-emerald-100 flex items-center justify-center gap-2 font-medium transition">
                <i class="fa-solid fa-database"></i> نسخ احتياطي واستعادة
            </button>
        </div>
    </aside>

    <!-- المحتوى الرئيسي -->
    <main class="flex-1 flex flex-col min-w-0">
        <!-- شريط علوي للجوال -->
        <header class="bg-emerald-800 text-white px-4 py-3 flex items-center justify-between shadow-md sticky top-0 z-30 md:hidden">
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-emerald-500 flex items-center justify-center text-white text-lg shadow">
                    <i class="fa-solid fa-basket-shopping"></i>
                </div>
                <div>
                    <h1 class="font-bold text-base leading-none">نظام إدارة البقالة</h1>
                    <span id="sync-status-mobile" class="text-[11px] text-emerald-300 flex items-center gap-1 mt-1">
                        <i class="fa-solid fa-circle text-[7px] text-emerald-400"></i> حفظ محلي تلقائي
                    </span>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <select id="currency-select-mobile" onchange="changeCurrency(this.value)" class="bg-emerald-700 text-white text-xs rounded-lg px-2 py-1.5 border border-emerald-600 outline-none">
                    <option value="ر.ي">ر.ي</option>
                    <option value="ر.س">ر.س</option>
                    <option value="ج.م">ج.م</option>
                    <option value="د.إ">د.إ</option>
                    <option value="$">$</option>
                </select>
                <button onclick="openBackupModal()" class="w-9 h-9 rounded-xl bg-emerald-700 flex items-center justify-center text-emerald-100 hover:bg-emerald-600">
                    <i class="fa-solid fa-gear"></i>
                </button>
            </div>
        </header>

        <!-- شريط الملخص السريع العلوي -->
        <div class="bg-white border-b border-gray-200 px-4 py-3 shadow-sm">
            <div class="max-w-7xl mx-auto grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <div class="bg-emerald-50 border border-emerald-100 rounded-xl p-2.5 flex items-center gap-3">
                    <div class="w-10 h-10 rounded-lg bg-emerald-600 text-white flex items-center justify-center text-lg shrink-0">
                        <i class="fa-solid fa-coins"></i>
                    </div>
                    <div class="min-w-0">
                        <p class="text-[11px] text-gray-500 font-medium truncate">إجمالي المبيعات</p>
                        <p id="top-total-sales" class="text-sm sm:text-base font-bold text-emerald-900 truncate">0</p>
                    </div>
                </div>
                <div class="bg-blue-50 border border-blue-100 rounded-xl p-2.5 flex items-center gap-3">
                    <div class="w-10 h-10 rounded-lg bg-blue-600 text-white flex items-center justify-center text-lg shrink-0">
                        <i class="fa-solid fa-sack-dollar"></i>
                    </div>
                    <div class="min-w-0">
                        <p class="text-[11px] text-gray-500 font-medium truncate">صافي الأرباح</p>
                        <p id="top-net-profit" class="text-sm sm:text-base font-bold text-blue-900 truncate">0</p>
                    </div>
                </div>
                <div class="bg-amber-50 border border-amber-100 rounded-xl p-2.5 flex items-center gap-3">
                    <div class="w-10 h-10 rounded-lg bg-amber-500 text-white flex items-center justify-center text-lg shrink-0">
                        <i class="fa-solid fa-boxes-packing"></i>
                    </div>
                    <div class="min-w-0">
                        <p class="text-[11px] text-gray-500 font-medium truncate">عدد الأصناف</p>
                        <p id="top-total-items" class="text-sm sm:text-base font-bold text-amber-900 truncate">0</p>
                    </div>
                </div>
                <div onclick="switchTab('inventory'); filterLowStock();" class="bg-rose-50 border border-rose-100 rounded-xl p-2.5 flex items-center gap-3 cursor-pointer hover:bg-rose-100 transition">
                    <div class="w-10 h-10 rounded-lg bg-rose-600 text-white flex items-center justify-center text-lg shrink-0">
                        <i class="fa-solid fa-triangle-exclamation"></i>
                    </div>
                    <div class="min-w-0">
                        <p class="text-[11px] text-gray-500 font-medium truncate">نواقص المخزون</p>
                        <p id="top-low-stock" class="text-sm sm:text-base font-bold text-rose-900 truncate">0 صنف</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- حاوية الأقسام -->
        <div class="p-4 max-w-7xl w-full mx-auto flex-1">

            <!-- 1. قسم نقطة البيع -->
            <section id="tab-pos" class="tab-content active">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <div class="lg:col-span-7 flex flex-col gap-4">
                        <div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-200">
                            <div class="flex flex-col sm:flex-row gap-2.5 justify-between items-center mb-3">
                                <h2 class="font-bold text-gray-800 flex items-center gap-2 text-base w-full sm:w-auto">
                                    <i class="fa-solid fa-store text-emerald-600"></i> اختر البضاعة للبيع
                                </h2>
                                <button onclick="openProductModal()" class="w-full sm:w-auto text-xs bg-emerald-50 text-emerald-700 hover:bg-emerald-100 font-bold px-3 py-2 rounded-xl border border-emerald-200 flex items-center justify-center gap-1.5 transition">
                                    <i class="fa-solid fa-plus"></i> تعريف صنف جديد سريع
                                </button>
                            </div>

                            <div class="flex flex-col sm:flex-row gap-2">
                                <div class="relative flex-1">
                                    <i class="fa-solid fa-magnifying-glass absolute right-3.5 top-3.5 text-gray-400"></i>
                                    <input type="text" id="pos-search" oninput="renderPOSProducts()" placeholder="ابحث باسم المنتج لبيعه فوراً..." class="w-full pr-10 pl-4 py-2.5 bg-gray-50 border border-gray-300 rounded-xl focus:ring-2 focus:ring-emerald-500 focus:bg-white outline-none text-sm">
                                </div>
                                <select id="pos-category-filter" onchange="renderPOSProducts()" class="bg-gray-50 border border-gray-300 rounded-xl px-3 py-2.5 text-sm font-medium outline-none focus:ring-2 focus:ring-emerald-500">
                                    <option value="all">جميع التصنيفات</option>
                                    <option value="مواد غذائية">مواد غذائية</option>
                                    <option value="ألبان وأجبان">ألبان وأجبان</option>
                                    <option value="مشروبات وعصائر">مشروبات وعصائر</option>
                                    <option value="معلبات">معلبات</option>
                                    <option value="منظفات">منظفات</option>
                                    <option value="حلويات وتسالي">حلويات وتسالي</option>
                                    <option value="أخرى">أخرى</option>
                                </select>
                            </div>
                        </div>

                        <div id="pos-products-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-3 max-h-[62vh] overflow-y-auto pr-1"></div>
                    </div>

                    <div class="lg:col-span-5">
                        <div class="bg-white rounded-2xl shadow-md border border-gray-200 flex flex-col h-full overflow-hidden sticky top-4">
                            <div class="bg-emerald-800 text-white p-4 flex items-center justify-between">
                                <div class="flex items-center gap-2">
                                    <i class="fa-solid fa-receipt text-xl text-emerald-300"></i>
                                    <div>
                                        <h3 class="font-bold text-base">فاتورة المبيعات الحالية</h3>
                                        <p class="text-[11px] text-emerald-200">اضغط على أي منتج لإضافته للفاتورة</p>
                                    </div>
                                </div>
                                <button onclick="clearCart()" class="text-xs bg-rose-500/20 hover:bg-rose-500 text-rose-100 px-2.5 py-1.5 rounded-lg border border-rose-400/30 transition flex items-center gap-1">
                                    <i class="fa-solid fa-trash-can"></i> إفراغ
                                </button>
                            </div>

                            <div class="p-3 bg-gray-50 border-b border-gray-200 grid grid-cols-2 gap-2">
                                <input type="text" id="cart-customer-name" placeholder="اسم الزبون (اختياري)" class="bg-white border border-gray-300 rounded-lg px-3 py-1.5 text-xs outline-none focus:border-emerald-500">
                                <select id="cart-payment-type" class="bg-white border border-gray-300 rounded-lg px-2 py-1.5 text-xs outline-none focus:border-emerald-500 font-medium">
                                    <option value="نقداً">الدفع: نقداً (كاش)</option>
                                    <option value="شبكة / تحويل">الدفع: تحويل / محفظة</option>
                                    <option value="آجل (دين)">الدفع: آجل (على الحساب)</option>
                                </select>
                            </div>

                            <div id="cart-items-container" class="flex-1 p-3 space-y-2.5 max-h-[38vh] min-h-[220px] overflow-y-auto divide-y divide-gray-100"></div>

                            <div class="p-4 bg-gray-50 border-t border-gray-200 space-y-3">
                                <div class="flex justify-between items-center text-sm text-gray-600">
                                    <span>إجمالي عدد القطع المباعة:</span>
                                    <span id="cart-total-qty" class="font-bold text-gray-800">0</span>
                                </div>
                                <div class="flex justify-between items-center text-lg font-extrabold text-emerald-900 bg-emerald-100/70 p-3 rounded-xl border border-emerald-200">
                                    <span>المبلغ الإجمالي المطلوب:</span>
                                    <span id="cart-grand-total" class="text-xl text-emerald-700">0 ر.ي</span>
                                </div>

                                <button onclick="completeSale()" id="complete-sale-btn" class="w-full py-3.5 bg-emerald-600 hover:bg-emerald-700 active:scale-[0.99] text-white font-bold rounded-xl shadow-lg shadow-emerald-600/20 flex items-center justify-center gap-2 text-base transition">
                                    <i class="fa-solid fa-circle-check text-lg"></i>
                                    <span>تأكيد البيع وإصدار الفاتورة</span>
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 2. قسم إدارة البضائع والمخزون -->
            <section id="tab-inventory" class="tab-content">
                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 mb-4">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 mb-4">
                        <div>
                            <h2 class="text-lg font-bold text-gray-800 flex items-center gap-2">
                                <i class="fa-solid fa-boxes-stacked text-emerald-600"></i> سجل البضائع والمخزون
                            </h2>
                            <p class="text-xs text-gray-500">أدخل جميع بضائع البقالة، أسعار الشراء والبيع، والكميات المتوفرة</p>
                        </div>
                        <div class="flex flex-wrap gap-2 w-full sm:w-auto">
                            <button onclick="openRestockModal()" class="flex-1 sm:flex-initial bg-blue-600 hover:bg-blue-700 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-xl shadow-sm flex items-center justify-center gap-1.5 transition">
                                <i class="fa-solid fa-cart-plus"></i> توريد بضاعة (مشتريات)
                            </button>
                            <button onclick="openProductModal()" class="flex-1 sm:flex-initial bg-emerald-600 hover:bg-emerald-700 text-white text-xs sm:text-sm font-bold px-4 py-2.5 rounded-xl shadow-sm flex items-center justify-center gap-1.5 transition">
                                <i class="fa-solid fa-plus"></i> إضافة صنف جديد
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                        <div class="relative sm:col-span-2">
                            <i class="fa-solid fa-magnifying-glass absolute right-3.5 top-3 text-gray-400"></i>
                            <input type="text" id="inv-search" oninput="renderInventoryTable()" placeholder="ابحث عن صنف بالاسم أو التصنيف..." class="w-full pr-10 pl-4 py-2 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                        </div>
                        <select id="inv-stock-filter" onchange="renderInventoryTable()" class="bg-gray-50 border border-gray-300 rounded-xl px-3 py-2 text-sm font-medium outline-none focus:ring-2 focus:ring-emerald-500">
                            <option value="all">كل حالات المخزون</option>
                            <option value="low">الأصناف الناقصة أو المنتهية فقط</option>
                            <option value="available">الأصناف المتوفرة فقط</option>
                        </select>
                    </div>
                </div>

                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-right border-collapse">
                            <thead>
                                <tr class="bg-gray-50 text-gray-600 text-xs border-b border-gray-200">
                                    <th class="p-3.5 font-bold">اسم الصنف</th>
                                    <th class="p-3.5 font-bold">التصنيف</th>
                                    <th class="p-3.5 font-bold">سعر الشراء</th>
                                    <th class="p-3.5 font-bold">سعر البيع</th>
                                    <th class="p-3.5 font-bold">ربح القطعة</th>
                                    <th class="p-3.5 font-bold">الكمية المتبقية</th>
                                    <th class="p-3.5 font-bold">الكمية المباعة</th>
                                    <th class="p-3.5 font-bold text-center">إجراءات</th>
                                </tr>
                            </thead>
                            <tbody id="inventory-table-body" class="divide-y divide-gray-100 text-sm"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- 3. قسم سجل المشتريات -->
            <section id="tab-purchases" class="tab-content">
                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 mb-4 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3">
                    <div>
                        <h2 class="text-lg font-bold text-gray-800 flex items-center gap-2">
                            <i class="fa-solid fa-truck-ramp-box text-blue-600"></i> سجل المشتريات وتوريد البضائع
                        </h2>
                        <p class="text-xs text-gray-500">سجل بجميع البضائع التي قمت بشرائها وإدخالها للبقالة مع تكلفتها</p>
                    </div>
                    <button onclick="openRestockModal()" class="w-full sm:w-auto bg-blue-600 hover:bg-blue-700 text-white text-sm font-bold px-4 py-2.5 rounded-xl shadow-sm flex items-center justify-center gap-2 transition">
                        <i class="fa-solid fa-plus"></i> تسجيل فاتورة مشتريات جديدة
                    </button>
                </div>

                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
                    <div class="overflow-x-auto">
                        <table class="w-full text-right border-collapse">
                            <thead>
                                <tr class="bg-gray-50 text-gray-600 text-xs border-b border-gray-200">
                                    <th class="p-3.5 font-bold">التاريخ والوقت</th>
                                    <th class="p-3.5 font-bold">اسم الصنف</th>
                                    <th class="p-3.5 font-bold">المورد / الملاحظة</th>
                                    <th class="p-3.5 font-bold">الكمية المشتراة</th>
                                    <th class="p-3.5 font-bold">سعر شراء الوحدة</th>
                                    <th class="p-3.5 font-bold">إجمالي التكلفة</th>
                                    <th class="p-3.5 font-bold text-center">حذف</th>
                                </tr>
                            </thead>
                            <tbody id="purchases-table-body" class="divide-y divide-gray-100 text-sm"></tbody>
                        </table>
                    </div>
                </div>
            </section>

            <!-- 4. قسم سجل الفواتير -->
            <section id="tab-invoices" class="tab-content">
                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 mb-4 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3">
                    <div>
                        <h2 class="text-lg font-bold text-gray-800 flex items-center gap-2">
                            <i class="fa-solid fa-file-invoice-dollar text-emerald-600"></i> سجل فواتير المبيعات
                        </h2>
                        <p class="text-xs text-gray-500">جميع فواتير البيع التي أصدرتها مع إمكانية عرض التفاصيل أو الطباعة أو الإلغاء</p>
                    </div>
                    <div class="relative w-full sm:w-72">
                        <i class="fa-solid fa-magnifying-glass absolute right-3.5 top-3 text-gray-400"></i>
                        <input type="text" id="invoice-search" oninput="renderInvoicesList()" placeholder="ابحث برقم الفاتورة أو اسم الزبون..." class="w-full pr-10 pl-4 py-2 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                    </div>
                </div>

                <div id="invoices-list-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3.5"></div>
            </section>

            <!-- 5. قسم الجرد والتقارير الشاملة -->
            <section id="tab-reports" class="tab-content">
                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 p-4 mb-5">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 mb-4">
                        <div>
                            <h2 class="text-lg font-bold text-gray-800 flex items-center gap-2">
                                <i class="fa-solid fa-chart-pie text-emerald-600"></i> الجرد العام والتقارير المالية الشاملة
                            </h2>
                            <p class="text-xs text-gray-500">ملخص دقيق لكل ما تم بيعه وشراؤه والأرباح الصافية وقيمة البضاعة الموجودة</p>
                        </div>
                        <button onclick="window.print()" class="bg-gray-100 hover:bg-gray-200 text-gray-700 text-xs font-bold px-3.5 py-2 rounded-xl flex items-center gap-1.5 transition">
                            <i class="fa-solid fa-print"></i> طباعة تقرير الجرد
                        </button>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
                        <div class="p-4 rounded-2xl bg-gradient-to-br from-emerald-600 to-emerald-800 text-white shadow">
                            <p class="text-xs text-emerald-100 mb-1">إجمالي المبيعات (الدخل)</p>
                            <h3 id="rep-total-sales" class="text-2xl font-extrabold">0</h3>
                            <p id="rep-invoices-count" class="text-[11px] text-emerald-200 mt-2">من 0 فاتورة مبيعات</p>
                        </div>

                        <div class="p-4 rounded-2xl bg-gradient-to-br from-blue-600 to-blue-800 text-white shadow">
                            <p class="text-xs text-blue-100 mb-1">صافي الأرباح الفعلية</p>
                            <h3 id="rep-net-profit" class="text-2xl font-extrabold">0</h3>
                            <p class="text-[11px] text-blue-200 mt-2">بعد خصم تكلفة البضاعة المباعة</p>
                        </div>

                        <div class="p-4 rounded-2xl bg-gradient-to-br from-amber-500 to-amber-700 text-white shadow">
                            <p class="text-xs text-amber-100 mb-1">إجمالي تكلفة المشتريات</p>
                            <h3 id="rep-total-purchases" class="text-2xl font-extrabold">0</h3>
                            <p class="text-[11px] text-amber-100 mt-2">مجموع فواتير الشراء المسجلة</p>
                        </div>

                        <div class="p-4 rounded-2xl bg-gradient-to-br from-purple-600 to-purple-800 text-white shadow">
                            <p class="text-xs text-purple-100 mb-1">قيمة البضاعة الموجودة حالياً</p>
                            <h3 id="rep-inventory-value" class="text-2xl font-extrabold">0</h3>
                            <p id="rep-inventory-sell-value" class="text-[11px] text-purple-200 mt-2">بسعر البيع: 0</p>
                        </div>
                    </div>
                </div>

                <div class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
                    <div class="p-4 border-b border-gray-200 flex flex-col sm:flex-row justify-between items-start sm:items-center gap-2">
                        <h3 class="font-bold text-gray-800 text-base flex items-center gap-2">
                            <i class="fa-solid fa-clipboard-check text-emerald-600"></i> جدول جرد الأصناف التفصيلي
                        </h3>
                        <span class="text-xs text-gray-500">مرتب حسب الأكثر مبيعاً</span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-right border-collapse">
                            <thead>
                                <tr class="bg-gray-50 text-gray-600 text-xs border-b border-gray-200">
                                    <th class="p-3.5 font-bold">الصنف</th>
                                    <th class="p-3.5 font-bold">الكمية المتبقية</th>
                                    <th class="p-3.5 font-bold text-emerald-700">الكمية المباعة</th>
                                    <th class="p-3.5 font-bold">سعر الشراء</th>
                                    <th class="p-3.5 font-bold">سعر البيع</th>
                                    <th class="p-3.5 font-bold text-emerald-700">إجمالي المبيعات</th>
                                    <th class="p-3.5 font-bold text-blue-700">صافي الربح من الصنف</th>
                                </tr>
                            </thead>
                            <tbody id="audit-table-body" class="divide-y divide-gray-100 text-sm"></tbody>
                        </table>
                    </div>
                </div>
            </section>

        </div>
    </main>

    <!-- شريط التنقل السفلي للجوال -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 shadow-lg flex justify-around items-center z-40 py-1.5 px-1">
        <button onclick="switchTab('pos')" id="nav-mobile-pos" class="flex flex-col items-center justify-center py-1 px-2 rounded-xl text-emerald-600 font-bold flex-1">
            <i class="fa-solid fa-cash-register text-lg mb-0.5"></i>
            <span class="text-[11px]">البيع</span>
        </button>
        <button onclick="switchTab('inventory')" id="nav-mobile-inventory" class="flex flex-col items-center justify-center py-1 px-2 rounded-xl text-gray-500 font-medium flex-1">
            <i class="fa-solid fa-boxes-stacked text-lg mb-0.5"></i>
            <span class="text-[11px]">البضائع</span>
        </button>
        <button onclick="switchTab('purchases')" id="nav-mobile-purchases" class="flex flex-col items-center justify-center py-1 px-2 rounded-xl text-gray-500 font-medium flex-1">
            <i class="fa-solid fa-truck-ramp-box text-lg mb-0.5"></i>
            <span class="text-[11px]">المشتريات</span>
        </button>
        <button onclick="switchTab('invoices')" id="nav-mobile-invoices" class="flex flex-col items-center justify-center py-1 px-2 rounded-xl text-gray-500 font-medium flex-1">
            <i class="fa-solid fa-file-invoice-dollar text-lg mb-0.5"></i>
            <span class="text-[11px]">الفواتير</span>
        </button>
        <button onclick="switchTab('reports')" id="nav-mobile-reports" class="flex flex-col items-center justify-center py-1 px-2 rounded-xl text-gray-500 font-medium flex-1">
            <i class="fa-solid fa-chart-pie text-lg mb-0.5"></i>
            <span class="text-[11px]">الجرد</span>
        </button>
    </nav>

    <!-- 1. نافذة إضافة / تعديل منتج -->
    <div id="product-modal" class="fixed inset-0 bg-black/60 z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl overflow-hidden">
            <div class="bg-emerald-800 text-white px-5 py-4 flex justify-between items-center">
                <h3 id="product-modal-title" class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-box-open"></i> إضافة صنف جديد للبقالة
                </h3>
                <button onclick="closeProductModal()" class="text-emerald-200 hover:text-white text-lg">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <form id="product-form" onsubmit="saveProduct(event)" class="p-5 space-y-3.5">
                <input type="hidden" id="prod-id">
                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">اسم الصنف / البضاعة *</label>
                    <input type="text" id="prod-name" required placeholder="مثال: أرز بسمتي 5 كيلو، حليب، سكر..." class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500 focus:bg-white">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">التصنيف</label>
                        <select id="prod-category" class="w-full px-3 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                            <option value="مواد غذائية">مواد غذائية</option>
                            <option value="ألبان وأجبان">ألبان وأجبان</option>
                            <option value="مشروبات وعصائر">مشروبات وعصائر</option>
                            <option value="معلبات">معلبات</option>
                            <option value="منظفات">منظفات</option>
                            <option value="حلويات وتسالي">حلويات وتسالي</option>
                            <option value="أخرى">أخرى</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">وحدة القياس</label>
                        <select id="prod-unit" class="w-full px-3 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                            <option value="حبة">حبة / قطعة</option>
                            <option value="كيلو">كيلو</option>
                            <option value="كرتون">كرتون</option>
                            <option value="كيس">كيس</option>
                            <option value="علبة">علبة</option>
                            <option value="باكت">باكت</option>
                        </select>
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">سعر الشراء (التكلفة) *</label>
                        <input type="number" id="prod-cost" required min="0" step="any" placeholder="0" class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-emerald-700 mb-1">سعر البيع للزبون *</label>
                        <input type="number" id="prod-price" required min="0" step="any" placeholder="0" class="w-full px-3.5 py-2.5 bg-emerald-50/50 border border-emerald-300 rounded-xl text-sm font-bold outline-none focus:ring-2 focus:ring-emerald-500">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">الكمية المتوفرة حالياً *</label>
                        <input type="number" id="prod-stock" required min="0" step="any" placeholder="0" class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">التنبيه عند نقص الكمية عن</label>
                        <input type="number" id="prod-min" required min="0" step="any" value="5" class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-emerald-500">
                    </div>
                </div>
                <div class="pt-3 flex gap-2">
                    <button type="submit" class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white font-bold py-2.5 rounded-xl shadow transition">حفظ البيانات</button>
                    <button type="button" onclick="closeProductModal()" class="px-5 bg-gray-100 hover:bg-gray-200 text-gray-700 font-semibold py-2.5 rounded-xl transition">إلغاء</button>
                </div>
            </form>
        </div>
    </div>

    <!-- 2. نافذة تسجيل مشتريات -->
    <div id="restock-modal" class="fixed inset-0 bg-black/60 z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl overflow-hidden">
            <div class="bg-blue-800 text-white px-5 py-4 flex justify-between items-center">
                <h3 class="font-bold text-base flex items-center gap-2">
                    <i class="fa-solid fa-cart-flatbed"></i> تسجيل شراء بضاعة (تغذية المخزون)
                </h3>
                <button onclick="closeRestockModal()" class="text-blue-200 hover:text-white text-lg">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <form id="restock-form" onsubmit="savePurchase(event)" class="p-5 space-y-3.5">
                <div>
                    <label class="block text-xs font-bold text-gray-700 mb-1">اختر الصنف المراد زيادة كميته *</label>
                    <select id="restock-prod-id" required onchange="onRestockProductChange()" class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-blue-500"></select>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">الكمية المشتراة الجديدة *</label>
                        <input type="number" id="restock-qty" required min="0.1" step="any" placeholder="مثال: 10" class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-300 rounded-xl text-sm outline-none focus:ring-2 focus:ring-blue-500">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-700 mb-1">سعر شراء الوحدة *</label>
                        <input type="number" id="restock-cost" required min="0
