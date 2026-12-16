[code_artifact (2).html](https://github.com/user-attachments/files/36471160/code_artifact.2.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نظام محاسبة منشرة مسكنة الحديثة</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
        },
      },
    };
  </script>
  <style>
    @page {
      size: A4 portrait;
      margin: 7mm;
    }

    @media print {
      html, body {
        background: #ffffff !important;
        color: #000000 !important;
        padding: 0 !important;
        margin: 0 !important;
        width: 100% !important;
        height: auto !important;
        overflow: visible !important;
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
      }
      .no-print,
      header,
      nav,
      #statusBanner,
      #modalOverlay {
        display: none !important;
      }
      .max-w-6xl {
        max-width: 100% !important;
        width: 100% !important;
        padding: 0 !important;
        margin: 0 !important;
      }
      body.print-stone #sec0,
      body.print-stone #stoneInvoiceCard {
        display: block !important;
      }
      body.print-stone #sec0 > div:not(#stoneInvoiceCard),
      body.print-stone #sec1,
      body.print-stone #sec2,
      body.print-stone #sec3,
      body.print-stone #sec4,
      body.print-stone #sec5 {
        display: none !important;
      }
      body.print-sink #sec1,
      body.print-sink #sinkInvoiceCard {
        display: block !important;
      }
      body.print-sink #sec1 > div:not(#sinkInvoiceCard),
      body.print-sink #sec0,
      body.print-sink #sec2,
      body.print-sink #sec3,
      body.print-sink #sec4,
      body.print-sink #sec5 {
        display: none !important;
      }
      .print-card {
        box-shadow: none !important;
        border: 1px solid #94a3b8 !important;
        border-radius: 8px !important;
        padding: 10px 12px !important;
        margin: 0 !important;
        break-inside: avoid !important;
        page-break-inside: avoid !important;
      }
      .print-card * {
        break-inside: avoid !important;
        page-break-inside: avoid !important;
      }
      .print-card h2 {
        font-size: 13px !important;
        padding-bottom: 4px !important;
        margin-bottom: 6px !important;
      }
      .print-card h3 {
        font-size: 14px !important;
      }
      .print-card table th,
      .print-card table td {
        padding: 3px 6px !important;
        font-size: 11px !important;
        line-height: 1.25 !important;
      }
      .print-header-box {
        padding: 7px 10px !important;
        margin-bottom: 7px !important;
        border-bottom-width: 2px !important;
      }
      .print-meta-grid {
        padding: 6px 8px !important;
        margin-bottom: 6px !important;
        gap: 6px !important;
        font-size: 11px !important;
      }
      .print-diagram-box {
        padding: 5px 8px !important;
        margin-bottom: 6px !important;
      }
      .print-diagram-box svg {
        max-height: 118px !important;
        width: auto !important;
        max-width: 100% !important;
      }
      .print-summary-box {
        padding: 6px 8px !important;
        margin-top: 6px !important;
        margin-bottom: 6px !important;
        gap: 6px !important;
        font-size: 11px !important;
      }
      .print-total-bar {
        padding: 7px 10px !important;
        margin-top: 6px !important;
      }
      .print-total-bar span {
        font-size: 12px !important;
      }
      .print-total-bar strong {
        font-size: 15px !important;
      }
    }
  </style>
</head>
<body class="bg-slate-100 text-slate-900 font-sans antialiased min-h-screen selection:bg-amber-200 selection:text-slate-900 print-stone">
  <div class="max-w-6xl mx-auto px-3 sm:px-6 py-4 sm:py-6">

    <!-- ترويسة التطبيق الرئيسية -->
    <header class="no-print bg-[#1e293b] text-white rounded-2xl p-4 sm:p-5 shadow-md mb-5">
      <div class="flex flex-wrap items-center justify-between gap-2 mb-3.5">
        <div>
          <h1 class="text-lg sm:text-xl font-extrabold tracking-tight text-amber-400">
            منشرة مسكنة الحديثة - النظام المحاسبي المتكامل
          </h1>
          <p class="text-xs text-slate-300 mt-0.5">
            للاستفسار: <span dir="ltr" class="font-bold text-white">09881301630</span> • حاسبة الحجر • حاسبة المجالي • الصندوق • الزبائن والموردون
          </p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <span id="gmailSyncBadge" class="text-xs bg-slate-800 border border-slate-600 text-slate-300 px-3 py-1 rounded-full font-semibold">
            جيميل: غير مرتبط
          </span>
          <span class="text-xs bg-slate-800 border border-slate-600 text-emerald-300 px-3 py-1 rounded-full font-bold">
            رصيد الصندوق: <strong id="headerCashBalance">$0.00</strong>
          </span>
        </div>
      </div>

      <!-- شريط التنقل بين التبويبات الستة -->
      <nav class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2">
        <button
          type="button"
          id="tabBtn0"
          class="py-2.5 px-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer bg-[#d97706] text-white shadow-sm"
        >
          1. حاسبة الحجر
        </button>
        <button
          type="button"
          id="tabBtn1"
          class="py-2.5 px-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer bg-slate-700 hover:bg-slate-600 text-slate-100"
        >
          2. حاسبة المجالي
        </button>
        <button
          type="button"
          id="tabBtn2"
          class="py-2.5 px-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer bg-slate-700 hover:bg-slate-600 text-slate-100"
        >
          3. الصندوق والنقد
        </button>
        <button
          type="button"
          id="tabBtn3"
          class="py-2.5 px-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer bg-slate-700 hover:bg-slate-600 text-slate-100"
        >
          4. فواتير الزبائن
        </button>
        <button
          type="button"
          id="tabBtn4"
          class="py-2.5 px-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer bg-slate-700 hover:bg-slate-600 text-slate-100"
        >
          5. البضاعة الداخلة
        </button>
        <button
          type="button"
          id="tabBtn5"
          class="py-2.5 px-2.5 rounded-xl text-xs sm:text-sm font-bold transition-all cursor-pointer bg-slate-700 hover:bg-slate-600 text-slate-100"
        >
          6. الأسعار وجيميل
        </button>
      </nav>
    </header>

    <!-- صندوق الإشعارات -->
    <div
      id="statusBanner"
      role="status"
      class="hidden mb-4 rounded-xl px-4 py-3 text-sm font-semibold border transition-all"
    ></div>

    <!-- ===================================================================== -->
    <!-- التبويب 1 (sec0): حاسبة الحجر والمترية                                -->
    <!-- ===================================================================== -->
    <section id="sec0" class="space-y-4">
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 mb-4 border-b border-slate-100">
          <h2 class="text-base font-bold text-[#1e293b]">1. إضافة قياس حجر إلى الفاتورة</h2>
          <span id="stoneEditBadge" class="hidden text-xs bg-amber-100 text-amber-800 px-2.5 py-1 rounded-lg font-bold">
            وضع تعديل السطر
          </span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-3.5">
          <div>
            <label for="stonePresetSel" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              اختيار سريع من أصناف الحجر المحفوظة
            </label>
            <select
              id="stonePresetSel"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-slate-50 text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            ></select>
          </div>
          <div>
            <label for="stoneItemName" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              البيان / اسم الصنف
            </label>
            <input
              type="text"
              id="stoneItemName"
              placeholder="مثال: حجر أبيض تلبيس 30×60"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 mb-4">
          <div class="col-span-2 sm:col-span-1">
            <label for="stoneUnitType" class="block text-xs font-bold text-slate-700 mb-1.5">نوع القياس</label>
            <select
              id="stoneUnitType"
              class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            >
              <option value="sqm">متر مربع (م²)</option>
              <option value="lm">متر طولي (م.ط)</option>
            </select>
          </div>
          <div>
            <label for="stoneQty" class="block text-xs font-bold text-slate-700 mb-1.5">العدد (قطعة)</label>
            <input
              type="number"
              id="stoneQty"
              value="1"
              min="1"
              step="1"
              class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="stoneLength" class="block text-xs font-bold text-slate-700 mb-1.5">الطول (سم)</label>
            <input
              type="number"
              id="stoneLength"
              value="60"
              min="0"
              step="any"
              class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div id="stoneWidthWrap">
            <label for="stoneWidth" class="block text-xs font-bold text-slate-700 mb-1.5">العرض (سم)</label>
            <input
              type="number"
              id="stoneWidth"
              value="30"
              min="0"
              step="any"
              class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="stonePrice" class="block text-xs font-bold text-slate-700 mb-1.5">السعر ($)</label>
            <input
              type="number"
              id="stonePrice"
              value="18"
              min="0"
              step="any"
              class="w-full px-3 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-3 bg-slate-50 border border-slate-200/80 rounded-xl p-3">
          <div class="text-xs sm:text-sm text-slate-700">
            معاينة السطر:
            <strong id="stoneLinePreviewQty" class="text-[#d97706] font-extrabold mx-1">0.180 م²</strong>
            | الإجمالي:
            <strong id="stoneLinePreviewTot" class="text-slate-900 font-extrabold mx-1">$3.24</strong>
          </div>
          <div class="flex items-center gap-2">
            <button
              type="button"
              id="btnCancelStoneEdit"
              class="hidden px-3.5 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs sm:text-sm font-bold cursor-pointer"
            >
              إلغاء التعديل
            </button>
            <button
              type="button"
              id="btnAddStoneRow"
              class="px-4 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white text-xs sm:text-sm font-bold cursor-pointer shadow-sm"
            >
              + إضافة السطر للفاتورة
            </button>
          </div>
        </div>
      </div>

      <!-- بطاقة فاتورة الحجر التفصيلية (مضبوطة لورقة A4 واحدة) -->
      <div id="stoneInvoiceCard" class="print-card bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <div class="print-header-box bg-[#1e293b] text-white rounded-xl p-3.5 mb-3 flex flex-wrap items-center justify-between gap-2 border-b-4 border-[#d97706]">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-amber-400">منشرة مسكنة الحديثة</h3>
            <p class="text-[11px] text-slate-300">لتجارة وتفصيل الحجر الطبيعي والغرانيت</p>
          </div>
          <div class="text-left">
            <span class="text-[11px] text-slate-300 block">للاستفسار والطلب:</span>
            <strong dir="ltr" class="text-sm sm:text-base font-extrabold text-white tracking-wider">09881301630</strong>
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 pb-2 mb-3 border-b border-slate-100">
          <h2 class="text-sm sm:text-base font-bold text-[#1e293b]">فاتورة مبيعات حجر تفصيلية</h2>
          <div class="no-print flex flex-wrap items-center gap-2">
            <button
              type="button"
              id="btnSaveStoneToLedger"
              class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white text-xs sm:text-sm font-bold transition cursor-pointer shadow-sm"
            >
              حفظ الفاتورة + ترحيل الدفعة للصندوق
            </button>
            <button
              type="button"
              id="btnCopyStoneInv"
              class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold transition cursor-pointer shadow-sm"
            >
              نسخ نص الفاتورة
            </button>
            <button
              type="button"
              id="btnPrintStoneInv"
              class="px-3.5 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white text-xs sm:text-sm font-bold transition cursor-pointer shadow-sm"
            >
              طباعة ورقة واحدة (PDF)
            </button>
          </div>
        </div>

        <div class="no-print grid grid-cols-1 sm:grid-cols-5 gap-3 mb-4 bg-amber-50/50 border border-amber-200/70 rounded-xl p-3.5">
          <div>
            <label for="stCustName" class="block text-xs font-bold text-slate-700 mb-1">اسم الزبون</label>
            <input
              type="text"
              id="stCustName"
              placeholder="مثال: أبو أحمد"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="stCustPhone" class="block text-xs font-bold text-slate-700 mb-1">رقم هاتف الزبون</label>
            <input
              type="text"
              id="stCustPhone"
              placeholder="09xxxxxxxx"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="stInvDate" class="block text-xs font-bold text-slate-700 mb-1">التاريخ</label>
            <input
              type="date"
              id="stInvDate"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="stInvNo" class="block text-xs font-bold text-slate-700 mb-1">رقم الفاتورة</label>
            <input
              type="text"
              id="stInvNo"
              value="ST-1001"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="stPaidFirst" class="block text-xs font-bold text-slate-700 mb-1">الدفعة المقدمة ($)</label>
            <input
              type="number"
              id="stPaidFirst"
              value="0"
              min="0"
              step="any"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-bold text-green-700 focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="print-meta-grid grid grid-cols-2 sm:grid-cols-4 gap-2 bg-slate-50 border border-slate-200/80 rounded-xl p-3 mb-3 text-xs">
          <div>
            <span class="text-slate-500 font-semibold">رقم الفاتورة:</span>
            <strong id="stMetaNo" class="text-slate-900 font-extrabold mr-1">ST-1001</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">التاريخ:</span>
            <strong id="stMetaDate" class="text-slate-900 font-extrabold mr-1">-</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">الزبون:</span>
            <strong id="stMetaCust" class="text-slate-900 font-extrabold mr-1">زبون نقدي</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">هاتف الزبون:</span>
            <strong id="stMetaPhone" class="text-slate-900 font-extrabold mr-1">-</strong>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-200 text-slate-500 bg-slate-50/70">
                <th class="py-2 px-2 text-right font-bold">#</th>
                <th class="py-2 px-2 text-right font-bold">البيان / الصنف</th>
                <th class="py-2 px-2 text-right font-bold">القياسات (سم)</th>
                <th class="py-2 px-2 text-right font-bold">العدد</th>
                <th class="py-2 px-2 text-right font-bold">الكمية</th>
                <th class="py-2 px-2 text-right font-bold">السعر</th>
                <th class="py-2 px-2 text-left font-bold">الإجمالي</th>
                <th class="no-print py-2 px-2 text-left font-bold">إجراءات</th>
              </tr>
            </thead>
            <tbody id="stoneRowsBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>

        <div class="print-summary-box mt-3 grid grid-cols-2 sm:grid-cols-4 gap-2 bg-slate-50 border border-slate-200/80 rounded-xl p-3 text-xs">
          <div>
            <span class="text-slate-500 font-semibold">إجمالي المربع:</span>
            <strong id="stSumSqm" class="text-slate-900 font-extrabold mr-1">0.000 م²</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">إجمالي الطولي:</span>
            <strong id="stSumLm" class="text-slate-900 font-extrabold mr-1">0.000 م.ط</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">المدفوع:</span>
            <strong id="stSumPaid" class="text-green-600 font-extrabold mr-1">$0.00</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">المتبقي:</span>
            <strong id="stSumRem" class="text-red-600 font-extrabold mr-1">$0.00</strong>
          </div>
        </div>

        <div class="print-total-bar mt-2.5 bg-[#1e293b] text-white rounded-xl p-3.5 flex flex-wrap items-center justify-between gap-2 shadow-sm">
          <span class="text-sm font-bold">الإجمالي الكلي لفاتورة الحجر:</span>
          <div class="flex items-center gap-3">
            <button
              type="button"
              id="btnClearStoneRows"
              class="no-print px-3 py-1 rounded-lg bg-slate-700 hover:bg-slate-600 text-xs font-bold text-slate-200 cursor-pointer"
            >
              تفريغ الأسطر
            </button>
            <strong id="stGrandTot" class="text-lg sm:text-xl font-extrabold text-amber-400">$0.00</strong>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب 2 (sec1): حاسبة مجالي الغرانيت                                -->
    <!-- ===================================================================== -->
    <section id="sec1" class="hidden space-y-4">
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100 flex items-center justify-between">
          <span>1. شكل المجلى والقياسات (سم)</span>
          <span class="text-xs font-medium text-slate-500">عرض الطاولة الثابت: 65 سم</span>
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 mb-4">
          <button
            type="button"
            id="btnShapeL"
            class="p-3 rounded-xl border-2 text-sm font-bold transition-all cursor-pointer text-right border-[#d97706] bg-amber-50/80 text-amber-900"
          >
            حرف L (يخصم 65 سم من صافي الطول)
          </button>
          <button
            type="button"
            id="btnShapeI"
            class="p-3 rounded-xl border-2 text-sm font-bold transition-all cursor-pointer text-right border-slate-200 bg-white hover:border-slate-300 text-slate-700"
          >
            مستقيم (بدون خصم)
          </button>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-4">
          <div>
            <label id="lblLen1" for="len1" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              طول الضلع الأول (سم)
            </label>
            <input
              type="number"
              id="len1"
              value="320"
              min="0"
              step="any"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>

          <div id="wrapLen2">
            <label for="len2" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              طول الضلع الثاني (سم)
            </label>
            <input
              type="number"
              id="len2"
              value="250"
              min="0"
              step="any"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
          <div>
            <label for="selGranite" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              نوع الغرانيت ($/م²)
            </label>
            <select
              id="selGranite"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            ></select>
          </div>

          <div>
            <label for="selWork" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              مصانعة الطاولة (-120 سم)
            </label>
            <select
              id="selWork"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            ></select>
          </div>
        </div>
      </div>

      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          2. القطع الملحقة والإضافات
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-3.5">
          <div>
            <label for="selSkirt" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              النعلة (كامل الطول)
            </label>
            <select
              id="selSkirt"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            >
              <option value="10">10 سم رسم (4$/م)</option>
              <option value="6">6 سم حف (2$/م)</option>
              <option value="0">بدون نعلة</option>
            </select>
          </div>

          <div>
            <label for="selWall" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              نعلة حائط (65 سم)
            </label>
            <select
              id="selWall"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            >
              <option value="0">لا يوجد</option>
              <option value="1">طرف واحد (+65 سم)</option>
              <option value="2">طرفين (+130 سم)</option>
            </select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-4">
          <div>
            <label for="inpStands" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              الوقافات (كل 85 سم = 7$)
            </label>
            <input
              type="number"
              id="inpStands"
              min="0"
              step="1"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>

          <div>
            <label for="inpLegs" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              القوائم (100×65 | 3$/م عرضي)
            </label>
            <input
              type="number"
              id="inpLegs"
              value="0"
              min="0"
              step="1"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-slate-900 font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="space-y-2.5 mb-4">
          <label class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200/90 cursor-pointer hover:bg-slate-100/70 transition">
            <input
              type="checkbox"
              id="chkBase"
              checked
              class="w-4 h-4 accent-[#d97706] rounded cursor-pointer shrink-0"
            />
            <span class="text-xs sm:text-sm font-semibold text-slate-800">
              طبة (10 سم، 2$/م) + مرايا (7 سم بدون مصانعة) [الطول - 110 سم]
            </span>
          </label>

          <label class="flex items-center gap-3 p-3 rounded-xl bg-slate-50 border border-slate-200/90 cursor-pointer hover:bg-slate-100/70 transition">
            <input
              type="checkbox"
              id="chkCut"
              checked
              class="w-4 h-4 accent-[#d97706] rounded cursor-pointer shrink-0"
            />
            <span class="text-xs sm:text-sm font-semibold text-slate-800">
              فتحة جرن المغسلة (+10$)
            </span>
          </label>

          <div class="flex flex-wrap items-center justify-between gap-2.5 p-3 rounded-xl bg-slate-50 border border-slate-200/90">
            <label class="flex items-center gap-3 cursor-pointer m-0">
              <input
                type="checkbox"
                id="chkSink"
                class="w-4 h-4 accent-[#d97706] rounded cursor-pointer shrink-0"
              />
              <span class="text-xs sm:text-sm font-semibold text-slate-800">
                إضافة جرن مغسلة ($)
              </span>
            </label>
            <input
              type="number"
              id="inpSinkPrice"
              value="0"
              min="0"
              step="any"
              aria-label="سعر جرن المغسلة بالدولار"
              class="w-28 px-3 py-1.5 rounded-lg border border-slate-300 bg-white text-sm font-bold text-slate-900 focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div>
          <label class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
            إضافات أخرى للمجلى (مثل: رفوف، ثقب خلاط، إكسسوارات)
          </label>
          <div class="grid grid-cols-1 sm:grid-cols-[1fr_130px_auto] gap-2">
            <input
              type="text"
              id="exName"
              placeholder="البيان (مثال: رفوف)"
              class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
            <input
              type="number"
              id="exPrice"
              placeholder="السعر ($)"
              min="0"
              step="any"
              class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
            <button
              type="button"
              id="btnAddEx"
              class="px-4 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white font-bold text-sm transition cursor-pointer shadow-sm"
            >
              + إضافة
            </button>
          </div>
          <div id="exList" class="mt-2.5 space-y-2"></div>
        </div>
      </div>

      <!-- بطاقة فاتورة المجلى التفصيلية (مضبوطة لورقة A4 واحدة مع الرسمة) -->
      <div id="sinkInvoiceCard" class="print-card bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <div class="print-header-box bg-[#1e293b] text-white rounded-xl p-3.5 mb-3 flex flex-wrap items-center justify-between gap-2 border-b-4 border-[#d97706]">
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-amber-400">منشرة مسكنة الحديثة</h3>
            <p class="text-[11px] text-slate-300">تفصيل مجالي الغرانيت والرخام والواجهات الحجرية</p>
          </div>
          <div class="text-left">
            <span class="text-[11px] text-slate-300 block">للاستفسار والطلب:</span>
            <strong dir="ltr" class="text-sm sm:text-base font-extrabold text-white tracking-wider">09881301630</strong>
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 pb-2 mb-3 border-b border-slate-100">
          <h2 class="text-sm sm:text-base font-bold text-[#1e293b]">فاتورة مجلى غرانيت تفصيلية</h2>
          <div class="no-print flex flex-wrap items-center gap-2">
            <button
              type="button"
              id="btnSaveSinkToLedger"
              class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white text-xs sm:text-sm font-bold transition cursor-pointer shadow-sm"
            >
              حفظ الفاتورة + ترحيل الدفعة للصندوق
            </button>
            <button
              type="button"
              id="btnCopySinkInv"
              class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold transition cursor-pointer shadow-sm"
            >
              نسخ نص الفاتورة
            </button>
            <button
              type="button"
              id="btnPrintSinkInv"
              class="px-3.5 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white text-xs sm:text-sm font-bold transition cursor-pointer shadow-sm"
            >
              طباعة ورقة واحدة (PDF)
            </button>
          </div>
        </div>

        <div class="no-print grid grid-cols-1 sm:grid-cols-5 gap-3 mb-4 bg-amber-50/50 border border-amber-200/70 rounded-xl p-3.5">
          <div>
            <label for="invCustomer" class="block text-xs font-bold text-slate-700 mb-1">اسم الزبون</label>
            <input
              type="text"
              id="invCustomer"
              placeholder="مثال: أبو محمد"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="invCustPhone" class="block text-xs font-bold text-slate-700 mb-1">رقم هاتف الزبون</label>
            <input
              type="text"
              id="invCustPhone"
              placeholder="09xxxxxxxx"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="invDate" class="block text-xs font-bold text-slate-700 mb-1">التاريخ</label>
            <input
              type="date"
              id="invDate"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="invNumber" class="block text-xs font-bold text-slate-700 mb-1">رقم الفاتورة</label>
            <input
              type="text"
              id="invNumber"
              value="GR-1001"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="invPaidFirst" class="block text-xs font-bold text-slate-700 mb-1">الدفعة الأولى ($)</label>
            <input
              type="number"
              id="invPaidFirst"
              value="0"
              min="0"
              step="any"
              class="w-full px-3 py-2 rounded-lg border border-slate-300 bg-white text-sm font-bold text-green-700 focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="print-meta-grid grid grid-cols-2 sm:grid-cols-5 gap-2 bg-slate-50 border border-slate-200/80 rounded-xl p-2.5 mb-2.5 text-xs">
          <div>
            <span class="text-slate-500 font-semibold">رقم الفاتورة:</span>
            <strong id="metaInvNo" class="text-slate-900 font-extrabold mr-1">GR-1001</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">التاريخ:</span>
            <strong id="metaInvDate" class="text-slate-900 font-extrabold mr-1">-</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">الزبون:</span>
            <strong id="metaInvCustomer" class="text-slate-900 font-extrabold mr-1">زبون نقدي</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">النوع:</span>
            <strong id="metaGraniteName" class="text-[#d97706] font-extrabold mr-1">-</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">الشكل:</span>
            <strong id="metaShapeName" class="text-slate-900 font-extrabold mr-1">حرف L</strong>
          </div>
        </div>

        <!-- الرسمة التوضيحية الهندسية للمجلى (SVG) -->
        <div class="print-diagram-box bg-slate-50 border border-slate-200 rounded-xl p-2.5 mb-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-1.5">
            <span class="text-xs font-extrabold text-[#1e293b]">
              مخطط قياسات المجلى التوضيحي
            </span>
            <span class="text-[11px] font-bold bg-amber-100 text-amber-900 px-2 py-0.5 rounded-full">
              عرض الطاولة الثابت: 65 سم
            </span>
          </div>
          <div id="sinkDiagramBox" class="w-full flex justify-center items-center bg-white border border-slate-200/80 rounded-lg p-1.5 overflow-hidden"></div>
        </div>

        <div class="print-summary-box grid grid-cols-3 gap-2 bg-slate-50 border border-slate-200/80 rounded-xl p-2.5 mb-2.5 text-xs">
          <div>
            <span class="text-slate-500 font-semibold">الطول الخام:</span>
            <strong id="sumRaw" class="text-slate-900 font-extrabold mr-1">0 سم</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">الطول الصافي:</span>
            <strong id="sumNet" class="text-slate-900 font-extrabold mr-1">0 سم</strong>
          </div>
          <div>
            <span class="text-slate-500 font-semibold">إجمالي الغرانيت:</span>
            <strong id="sumSqm" class="text-[#d97706] font-extrabold mr-1">0.000 م²</strong>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-200 text-slate-500 bg-slate-50/70">
                <th class="py-1.5 px-2 text-right font-bold">البند</th>
                <th class="py-1.5 px-2 text-left font-bold">القيمة</th>
              </tr>
            </thead>
            <tbody id="invBody" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>

        <div class="print-summary-box mt-2.5 grid grid-cols-2 gap-2 bg-slate-50 border border-slate-200/80 rounded-xl p-2.5 text-xs">
          <div>
            <span class="text-slate-500 font-semibold">الدفعة الأولى:</span>
            <strong id="sinkSumPaid" class="text-green-600 font-extrabold mr-1">$0.00</strong>
          </div>
          <div class="text-left">
            <span class="text-slate-500 font-semibold">المتبقي:</span>
            <strong id="sinkSumRem" class="text-red-600 font-extrabold mr-1">$0.00</strong>
          </div>
        </div>

        <div class="print-total-bar mt-2.5 bg-[#1e293b] text-white rounded-xl p-3.5 flex items-center justify-between shadow-sm">
          <span class="text-sm font-bold">الإجمالي النهائي للمجلى:</span>
          <strong id="grandTot" class="text-lg sm:text-xl font-extrabold text-amber-400">$0.00</strong>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب 3 (sec2): الصندوق وحركة النقد (المقبوضات والمصروفات)           -->
    <!-- ===================================================================== -->
    <section id="sec2" class="hidden space-y-4">
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
          <span class="text-xs font-bold text-slate-500 block">إجمالي المقبوضات (فواتير + إيداعات وديون)</span>
          <strong id="cashTotalIn" class="text-xl sm:text-2xl font-extrabold text-green-600 mt-1 block">$0.00</strong>
        </div>
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
          <span class="text-xs font-bold text-slate-500 block">إجمالي المدفوعات (عمال + مصاريف + سحوبات + موردون)</span>
          <strong id="cashTotalOut" class="text-xl sm:text-2xl font-extrabold text-red-600 mt-1 block">$0.00</strong>
        </div>
        <div class="bg-[#1e293b] text-white rounded-2xl p-4 shadow-sm border border-slate-700">
          <span class="text-xs font-bold text-slate-300 block">صافي الرصيد الحالي في الصندوق</span>
          <strong id="cashNetBalance" class="text-xl sm:text-2xl font-extrabold text-amber-400 mt-1 block">$0.00</strong>
        </div>
      </div>

      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          تسجيل حركة نقدية (مقبوضات خارجية أو مصروفات من الصندوق)
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-3.5">
          <div>
            <label for="cashDir" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              نوع الحركة النقدية
            </label>
            <select
              id="cashDir"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            >
              <option value="out">مدفوعات / صادر من الصندوق (-)</option>
              <option value="in">مقبوضات / وارد إلى الصندوق (+)</option>
            </select>
          </div>

          <div>
            <label for="cashCategory" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              التصنيف
            </label>
            <select
              id="cashCategory"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            ></select>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 mb-4">
          <div>
            <label for="cashAmount" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              المبلغ ($)
            </label>
            <input
              type="number"
              id="cashAmount"
              min="0"
              step="any"
              placeholder="0.00"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>

          <div>
            <label for="cashParty" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              الجهة / الشخص (عامل، صاحب العمل، مدين...)
            </label>
            <input
              type="text"
              id="cashParty"
              placeholder="مثال: أبو علي / صاحب العمل"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>

          <div>
            <label for="cashDate" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              التاريخ
            </label>
            <input
              type="date"
              id="cashDate"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="mb-4">
          <label for="cashNote" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
            البيان / التفصيل
          </label>
          <input
            type="text"
            id="cashNote"
            placeholder="مثال: يومية عمال المنشرة / صيانة منشار / إيداع رأس مال / تسديد دين قديم"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
        </div>

        <button
          type="button"
          id="btnAddCashTx"
          class="w-full py-3 px-4 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white font-bold text-sm transition cursor-pointer shadow-sm"
        >
          حفظ الحركة في الصندوق
        </button>
      </div>

      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 mb-3.5 border-b border-slate-100">
          <h2 class="text-base font-bold text-[#1e293b]">سجل حركات الصندوق التفصيلي</h2>
          <div class="flex items-center gap-2">
            <select
              id="cashFilter"
              class="px-3 py-1.5 rounded-xl border border-slate-300 bg-slate-50 text-xs sm:text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            >
              <option value="all">جميع الحركات</option>
              <option value="in">المقبوضات والواردات فقط (+)</option>
              <option value="out">المصروفات والمسحوبات فقط (-)</option>
            </select>
          </div>
        </div>
        <div id="cashTxList" class="space-y-2.5"></div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب 4 (sec3): سجل فواتير الزبائن والأقساط                          -->
    <!-- ===================================================================== -->
    <section id="sec3" class="hidden space-y-4">
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
          <span class="text-xs font-bold text-slate-500 block">إجمالي مبيعات الفواتير</span>
          <strong id="ledTotalSales" class="text-xl font-extrabold text-slate-900 mt-1 block">$0.00</strong>
        </div>
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
          <span class="text-xs font-bold text-slate-500 block">إجمالي المقبوضات من الزبائن</span>
          <strong id="ledTotalPaid" class="text-xl font-extrabold text-green-600 mt-1 block">$0.00</strong>
        </div>
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80">
          <span class="text-xs font-bold text-slate-500 block">إجمالي الذمم المتبقية</span>
          <strong id="ledTotalRem" class="text-xl font-extrabold text-red-600 mt-1 block">$0.00</strong>
        </div>
      </div>

      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 mb-3.5 border-b border-slate-100">
          <h2 class="text-base font-bold text-[#1e293b]">
            سجل فواتير الزبائن والأقساط (الحجر والمجالي)
          </h2>
          <span id="ledCountBadge" class="text-xs bg-slate-100 text-slate-700 px-3 py-1 rounded-full font-bold">
            0 فاتورة
          </span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-[1fr_180px] gap-3 mb-4">
          <input
            type="text"
            id="ledSearchInput"
            placeholder="بحث باسم الزبون، رقم الهاتف، أو رقم الفاتورة..."
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <select
            id="ledFilterType"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          >
            <option value="all">جميع الفواتير</option>
            <option value="stone">فواتير الحجر فقط</option>
            <option value="sink">فواتير المجالي فقط</option>
            <option value="unpaid">التي عليها رصيد متبقي</option>
          </select>
        </div>

        <div id="custLedgerList" class="space-y-3"></div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب 5 (sec4): البضاعة الداخلة / الموردون                         -->
    <!-- ===================================================================== -->
    <section id="sec4" class="hidden space-y-4">
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          تسجيل قيد بضاعة داخلة على المنشرة (حجر أو غرانيت)
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 mb-3.5">
          <div>
            <label for="incCategory" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              نوع البضاعة الداخلة
            </label>
            <select
              id="incCategory"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            >
              <option value="غرانيت">غرانيت (ألواح / قص)</option>
              <option value="حجر">حجر (كتل / تلبيس / خام)</option>
            </select>
          </div>

          <div>
            <label for="incGoods" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              اسم البضاعة / البيان
            </label>
            <input
              type="text"
              id="incGoods"
              placeholder="مثال: 15 لوح غرانيت غالكسي"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>

          <div>
            <label for="incCenter" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              اسم المركز / المورد
            </label>
            <input
              type="text"
              id="incCenter"
              placeholder="مثال: مركز الشام للحجر"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-4">
          <div>
            <label for="incTotal" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              المبلغ الكلي ($)
            </label>
            <input
              type="number"
              id="incTotal"
              min="0"
              step="any"
              placeholder="0.00"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>

          <div>
            <label for="incPay1" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
              الدفعة الأولى (تُخصم من الصندوق تلقائياً) ($)
            </label>
            <input
              type="number"
              id="incPay1"
              min="0"
              step="any"
              placeholder="0.00"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <button
          type="button"
          id="btnAddInc"
          class="w-full py-3 px-4 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white font-bold text-sm transition cursor-pointer shadow-sm"
        >
          حفظ قيد البضاعة الداخلة
        </button>
      </div>

      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          سجل البضائع الداخلة والدفعات للموردين
        </h2>
        <div id="incList" class="space-y-3"></div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- التبويب 6 (sec5): الأسعار والربط مع جيميل وأمان المعلومات            -->
    <!-- ===================================================================== -->
    <section id="sec5" class="hidden space-y-4">
      <!-- الربط السحابي مع حساب جيميل (Google Apps Script / Drive) -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 mb-3 border-b border-slate-100">
          <h2 class="text-base font-bold text-[#1e293b]">
            الربط التلقائي مع حساب جيميل (Google Drive عبر Apps Script)
          </h2>
          <span id="cloudStatusText" class="text-xs bg-slate-100 text-slate-700 px-3 py-1 rounded-full font-bold">
            آخر مزامنة: لم تتم بعد
          </span>
        </div>

        <p class="text-xs text-slate-600 mb-3 leading-relaxed">
          لربط البرنامج مباشرة بحساب الجيميل الخاص بك وحفظ قاعدة البيانات تلقائياً في Google Drive دون مرورها بأي طرف ثالث، أنشئ سكربت Apps Script داخل حسابك الجيميل ثم الصق رابط النشر (Web App URL) ومفتاح الحماية السري هنا:
        </p>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-3">
          <div>
            <label for="gsWebAppUrl" class="block text-xs font-bold text-slate-700 mb-1">
              رابط Google Apps Script Web App URL
            </label>
            <input
              type="url"
              id="gsWebAppUrl"
              placeholder="https://script.google.com/macros/s/.../exec"
              class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs sm:text-sm font-mono focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
          <div>
            <label for="gsSecretToken" class="block text-xs font-bold text-slate-700 mb-1">
              رمز أمان خاص بك (PIN / Secret Key)
            </label>
            <input
              type="password"
              id="gsSecretToken"
              placeholder="مثال: Mskana#2026"
              class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-xs sm:text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
            />
          </div>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-3 mb-3">
          <label class="flex items-center gap-2.5 text-xs sm:text-sm font-bold text-slate-800 cursor-pointer">
            <input
              type="checkbox"
              id="gsAutoSync"
              class="w-4 h-4 accent-[#d97706] rounded cursor-pointer"
            />
            <span>مزامنة تلقائية مع الجيميل عند كل تعديل أو حفظ</span>
          </label>

          <div class="flex flex-wrap gap-2">
            <button
              type="button"
              id="btnSaveCloudCfg"
              class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold cursor-pointer"
            >
              حفظ إعدادات الربط
            </button>
            <button
              type="button"
              id="btnPushCloud"
              class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white text-xs sm:text-sm font-bold cursor-pointer"
            >
              رفع نسخة الآن إلى جيميل
            </button>
            <button
              type="button"
              id="btnPullCloud"
              class="px-3.5 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white text-xs sm:text-sm font-bold cursor-pointer"
            >
              سحب أحدث نسخة من جيميل
            </button>
          </div>
        </div>

        <details class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-xs">
          <summary class="font-extrabold text-[#1e293b] cursor-pointer">
            عرض كود Google Apps Script الجاهز وخطوات الربط بحساب الجيميل (لأعلى درجات الأمان)
          </summary>
          <div class="mt-2.5 space-y-2 text-slate-700 leading-relaxed">
            <p>1. ادخل إلى <strong>script.google.com</strong> بحساب الجيميل الخاص بالمنشرة وأنشئ مشروعاً جديداً (New Project).</p>
            <p>2. انسخ الكود التالي وألصقه في ملف <code>Code.gs</code> ثم غيّر قيمة <code>SECRET_TOKEN</code> إلى رمز سري خاص بك:</p>
            <pre class="bg-[#1e293b] text-amber-200 p-3 rounded-lg overflow-x-auto text-[11px]" dir="ltr">const SECRET_TOKEN = "CHANGE_THIS_SECRET_TOKEN";
const FILE_NAME = "maskana_sawmill_secure_backup.json";

function authorize_(e) {
  const token = (e && e.parameter && e.parameter.token) || "";
  if (!SECRET_TOKEN || token !== SECRET_TOKEN) {
    throw new Error("Unauthorized");
  }
}

function getOrCreateFile_() {
  const files = DriveApp.getFilesByName(FILE_NAME);
  if (files.hasNext()) return files.next();
  return DriveApp.createFile(FILE_NAME, JSON.stringify({ updatedAt: new Date().toISOString(), payload: null }), MimeType.PLAIN_TEXT);
}

function doGet(e) {
  try {
    authorize_(e);
    const file = getOrCreateFile_();
    return ContentService.createTextOutput(file.getBlob().getDataAsString("UTF-8"))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ ok: false, error: err.message }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doPost(e) {
  try {
    authorize_(e);
    const body = JSON.parse((e && e.postData && e.postData.contents) || "{}");
    const file = getOrCreateFile_();
    const record = { updatedAt: new Date().toISOString(), payload: body.payload || null };
    file.setContent(JSON.stringify(record));
    return ContentService.createTextOutput(JSON.stringify({ ok: true, updatedAt: record.updatedAt }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ ok: false, error: err.message }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}</pre>
            <p>3. اضغط <strong>Deploy &gt; New deployment &gt; Web app</strong>، واجعل <em>Execute as</em> على <strong>Me</strong>، و<em>Who has access</em> على <strong>Anyone</strong> (لأن التحقق الفعلي يتم عبر <code>SECRET_TOKEN</code> السري الخاص بك)، ثم انسخ رابط <code>/exec</code> والصقه أعلاه.</p>
          </div>
        </details>
      </div>

      <!-- إرشادات أمان المعلومات والنسخ الاحتياطي المحلي -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-3 border-b border-slate-100">
          النسخ الاحتياطي (JSON) وأمان المعلومات
        </h2>

        <div class="bg-amber-50/70 border border-amber-200 rounded-xl p-3.5 mb-3.5 text-xs text-slate-800 space-y-1.5 leading-relaxed">
          <div class="font-extrabold text-amber-900">قواعد أمان البيانات والمعلومات:</div>
          <div>• <strong>عدم مشاركة الرابط والرمز السري:</strong> لا ترسل رابط Web App أو رمز الأمان لأي شخص خارجي؛ فهما مفتاح الوصول لملف النسخة الاحتياطية في حسابك.</div>
          <div>• <strong>استخدام حساب الجيميل الرسمي للمنشأة:</strong> اربط السكربت بحساب الجيميل الرئيسي للمنشأة مع تفعيل التحقق بخطوتين (2FA) على حساب جيميل.</div>
          <div>• <strong>النسخ الاحتياطي المحلي الدوري:</strong> صدّر ملف <code>JSON</code> أسبوعياً واحتفظ به على فلاشة أو قرص آمن، وتجنب فتح البرنامج من أجهزة عامة أو مشتركة.</div>
          <div>• <strong>ملاحظة تقنية حول الأمان:</strong> يعمل هذا التطبيق كملف HTML محلي يعتمد على <code>localStorage</code> في المتصفح وعلى رابط السكربت الذي تضبطه يدوياً، لذا فإن حماية جهاز اللابتوب بكلمة مرور قوية وتشفير القرص خطوة أساسية لحماية البيانات المحفوظة محلياً.</div>
        </div>

        <div class="flex flex-wrap gap-2.5">
          <button
            type="button"
            id="btnExportJson"
            class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold transition cursor-pointer"
          >
            تصدير نسخة احتياطية (JSON)
          </button>
          <button
            type="button"
            id="btnImportJson"
            class="px-4 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs sm:text-sm font-bold transition cursor-pointer"
          >
            استيراد نسخة احتياطية (JSON)
          </button>
          <input type="file" id="fileImportJson" accept=".json,application/json" class="hidden" />
          <button
            type="button"
            id="btnResetDefaults"
            class="px-4 py-2.5 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs sm:text-sm font-bold transition cursor-pointer"
          >
            إعادة ضبط الأسعار الافتراضية
          </button>
        </div>
      </div>

      <!-- إدارة أسعار الحجر -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          إدارة أسعار أصناف الحجر ($/م² أو $/م.ط)
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-[1fr_130px_120px_auto] gap-2 mb-4">
          <input
            type="text"
            id="newSName"
            placeholder="اسم صنف الحجر (مثال: حجر أبيض تلبيس)"
            class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <select
            id="newSUnit"
            class="w-full px-3 py-2 rounded-xl border border-slate-300 bg-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          >
            <option value="sqm">متر مربع (م²)</option>
            <option value="lm">متر طولي (م.ط)</option>
          </select>
          <input
            type="number"
            id="newSPrice"
            placeholder="السعر ($)"
            min="0"
            step="any"
            class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <button
            type="button"
            id="btnAddS"
            class="px-4 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white font-bold text-sm transition cursor-pointer shadow-sm"
          >
            إضافة
          </button>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-200 text-slate-500">
                <th class="py-2 text-right font-bold">الصنف</th>
                <th class="py-2 text-right font-bold">الوحدة</th>
                <th class="py-2 text-right font-bold">السعر ($)</th>
                <th class="py-2 text-left font-bold">إجراء</th>
              </tr>
            </thead>
            <tbody id="sList" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>

      <!-- إدارة أسعار الغرانيت -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          إدارة أنواع الغرانيت وأسعارها ($/م²)
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-[1fr_140px_auto] gap-2 mb-4">
          <input
            type="text"
            id="newGName"
            placeholder="اسم الغرانيت"
            class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <input
            type="number"
            id="newGPrice"
            placeholder="السعر ($/م²)"
            min="0"
            step="any"
            class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <button
            type="button"
            id="btnAddG"
            class="px-4 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white font-bold text-sm transition cursor-pointer shadow-sm"
          >
            إضافة
          </button>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-200 text-slate-500">
                <th class="py-2 text-right font-bold">النوع</th>
                <th class="py-2 text-right font-bold">السعر ($/م²)</th>
                <th class="py-2 text-left font-bold">إجراء</th>
              </tr>
            </thead>
            <tbody id="gList" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>

      <!-- إدارة أسعار المصانعة -->
      <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-slate-200/80">
        <h2 class="text-base font-bold text-[#1e293b] pb-2.5 mb-4 border-b border-slate-100">
          إدارة أنواع مصانعة الطاولات وأسعارها ($/م)
        </h2>

        <div class="grid grid-cols-1 sm:grid-cols-[1fr_140px_auto] gap-2 mb-4">
          <input
            type="text"
            id="newWName"
            placeholder="نوع المصانعة"
            class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <input
            type="number"
            id="newWPrice"
            placeholder="السعر ($/م)"
            min="0"
            step="any"
            class="w-full px-3.5 py-2 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-[#d97706]"
          />
          <button
            type="button"
            id="btnAddW"
            class="px-4 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white font-bold text-sm transition cursor-pointer shadow-sm"
          >
            إضافة
          </button>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-xs sm:text-sm border-collapse">
            <thead>
              <tr class="border-b border-slate-200 text-slate-500">
                <th class="py-2 text-right font-bold">المصانعة</th>
                <th class="py-2 text-right font-bold">السعر ($/م)</th>
                <th class="py-2 text-left font-bold">إجراء</th>
              </tr>
            </thead>
            <tbody id="wList" class="divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

  </div>

  <!-- نافذة معاينة تفاصيل فاتورة محفوظة -->
  <div
    id="modalOverlay"
    class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5"
  >
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto p-4 sm:p-6 shadow-xl border border-slate-200">
      <div class="flex items-center justify-between gap-2 pb-3 mb-3 border-b border-slate-100">
        <h3 id="modalTitle" class="text-base sm:text-lg font-extrabold text-slate-900">تفاصيل الفاتورة</h3>
        <button
          type="button"
          id="btnCloseModal"
          class="px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold cursor-pointer"
        >
          إغلاق ✕
        </button>
      </div>
      <div id="modalDiagramWrap" class="hidden mb-3 bg-slate-50 border border-slate-200 rounded-xl p-2 flex justify-center"></div>
      <pre
        id="modalBodyText"
        class="whitespace-pre-wrap font-sans text-xs sm:text-sm bg-slate-50 border border-slate-200 rounded-xl p-4 text-slate-800 leading-relaxed"
      ></pre>
      <div class="flex flex-wrap items-center justify-end gap-2 mt-4">
        <button
          type="button"
          id="btnModalCopy"
          class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs sm:text-sm font-bold cursor-pointer"
        >
          نسخ نص الفاتورة
        </button>
        <button
          type="button"
          id="btnModalLoad"
          class="px-4 py-2 rounded-xl bg-[#d97706] hover:bg-amber-700 text-white text-xs sm:text-sm font-bold cursor-pointer"
        >
          تحميل في الحاسبة للطباعة PDF
        </button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'maskana_modern_sawmill_v3';
      const CLOUD_CFG_KEY = 'maskana_gmail_cloud_cfg_v1';
      const WORKSHOP_NAME = 'منشرة مسكنة الحديثة';
      const WORKSHOP_PHONE = '09881301630';

      const DEFAULT_GRANITES = [
        { n: 'غالكسي أسود', p: 65 },
        { n: 'دبل بلاك', p: 55 },
        { n: 'نيو حلايب', p: 35 },
        { n: 'جندولا', p: 38 },
      ];

      const DEFAULT_WORKS = [
        { n: 'مبروم / طير', p: 5 },
        { n: 'شطف عادي', p: 3 },
        { n: 'دبل سماكة', p: 8 },
      ];

      const DEFAULT_STONES = [
        { n: 'حجر أبيض تلبيس', u: 'sqm', p: 18 },
        { n: 'شرشف واجهات', u: 'lm', p: 12 },
        { n: 'كرانيش حجر', u: 'lm', p: 15 },
        { n: 'بلاط حجر أرضيات', u: 'sqm', p: 22 },
      ];

      const CASH_OUT_CATS = [
        'أجور عمال المنشرة',
        'مصاريف المنشرة (كهرباء / صيانة / مستلزمات)',
        'مسحوبات صاحب العمل',
        'دفعة لمورد بضاعة',
        'مصاريف نثرية أخرى',
      ];

      const CASH_IN_CATS = [
        'إيداع من صاحب العمل',
        'تسديد دين قديم من زبون',
        'مقبوضات فاتورة مبيعات',
        'إيراد خارجي متنوع',
      ];

      const state = {
        activeTab: 0,
        shape: 'L',
        manualStands: false,
        editingStoneIdx: -1,
        modalInvoiceIdx: -1,
        granites: DEFAULT_GRANITES.map((x) => ({ ...x })),
        works: DEFAULT_WORKS.map((x) => ({ ...x })),
        stones: DEFAULT_STONES.map((x) => ({ ...x })),
        stoneRows: [],
        extras: [],
        invoices: [],
        incoming: [],
        cashTxs: [],
        cloud: {
          url: '',
          token: '',
          autoSync: false,
          lastSync: '',
        },
      };

      let bannerTimer = null;
      let cloudSyncTimer = null;

      function $(id) {
        return document.getElementById(id);
      }

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;')
          .replace(/'/g, '&#39;');
      }

      function todayISO() {
        return new Date().toISOString().slice(0, 10);
      }

      function showNotice(msg, isError) {
        const banner = $('statusBanner');
        if (!banner) return;
        banner.textContent = msg;
        banner.className =
          'mb-4 rounded-xl px-4 py-3 text-sm font-semibold border transition-all ' +
          (isError
            ? 'bg-red-50 text-red-700 border-red-200'
            : 'bg-amber-50 text-amber-900 border-amber-200');
        banner.classList.remove('hidden');

        if (bannerTimer) clearTimeout(bannerTimer);
        bannerTimer = setTimeout(() => {
          banner.classList.add('hidden');
        }, 3600);
      }

      function copyTextToClipboard(text, successMsg) {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.setAttribute('readonly', '');
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        ta.setSelectionRange(0, ta.value.length);

        let copied = false;
        try {
          copied = document.execCommand('copy');
        } catch (e) {
          copied = false;
        }
        document.body.removeChild(ta);

        if (copied) {
          showNotice(successMsg || 'تم نسخ نص الفاتورة بنجاح.');
        } else if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard
            .writeText(text)
            .then(() => showNotice(successMsg || 'تم نسخ نص الفاتورة بنجاح.'))
            .catch(() => showNotice('تعذر النسخ التلقائي في هذا المتصفح.', true));
        } else {
          showNotice('تعذر النسخ التلقائي في هذا المتصفح.', true);
        }
      }

      // =====================================================================
      // الطباعة على ورقة واحدة فقط (Single-Page A4 Print Fit)
      // =====================================================================
      function printSinglePageCard(cardId, modeClass) {
        document.body.classList.remove('print-stone', 'print-sink');
        document.body.classList.add(modeClass);

        const card = $(cardId);
        let appliedZoom = 1;

        if (card) {
          // ارتفاع A4 الصافي تقريباً 1020px بعد الهوامش
          const maxSinglePagePx = 990;
          const rectHeight = card.getBoundingClientRect().height || card.scrollHeight;
          if (rectHeight > maxSinglePagePx) {
            appliedZoom = Math.max(0.65, Number((maxSinglePagePx / rectHeight).toFixed(2)));
            card.style.zoom = String(appliedZoom);
          }
        }

        const cleanup = () => {
          if (card) card.style.zoom = '';
          window.removeEventListener('afterprint', cleanup);
        };
        window.addEventListener('afterprint', cleanup);

        window.print();
        setTimeout(cleanup, 1200);
      }

      // =====================================================================
      // رسم مخطط المجلى الهندسي التوضيحي (SVG)
      // =====================================================================
      function buildSinkDiagramSVG(shape, l1, l2) {
        const len1 = Math.max(0, parseFloat(l1) || 0);
        const len2 = Math.max(0, parseFloat(l2) || 0);

        if (shape === 'I') {
          return `
            <svg viewBox="0 0 520 155" class="w-full max-w-lg h-auto" xmlns="http://www.w3.org/2000/svg">
              <line x1="70" y1="24" x2="430" y2="24" stroke="#d97706" stroke-width="2" />
              <line x1="70" y1="18" x2="70" y2="30" stroke="#d97706" stroke-width="2" />
              <line x1="430" y1="18" x2="430" y2="30" stroke="#d97706" stroke-width="2" />
              <rect x="175" y="10" width="150" height="22" rx="6" fill="#fffbeb" stroke="#f59e0b" stroke-width="1" />
              <text x="250" y="25" text-anchor="middle" fill="#92400e" font-size="12.5" font-weight="800">
                الطول: ${len1} سم
              </text>

              <rect x="70" y="40" width="360" height="66" rx="4" fill="#e2e8f0" stroke="#1e293b" stroke-width="2.5" />
              <text x="250" y="78" text-anchor="middle" fill="#1e293b" font-size="13.5" font-weight="800">
                مجلى مستقيم (${len1} × 65 سم)
              </text>

              <line x1="450" y1="40" x2="450" y2="106" stroke="#0f172a" stroke-width="2" />
              <line x1="444" y1="40" x2="456" y2="40" stroke="#0f172a" stroke-width="2" />
              <line x1="444" y1="106" x2="456" y2="106" stroke="#0f172a" stroke-width="2" />
              <text x="486" y="77" text-anchor="middle" fill="#0f172a" font-size="12" font-weight="800">
                العرض: 65 سم
              </text>

              <text x="250" y="132" text-anchor="middle" fill="#64748b" font-size="11" font-weight="600">
                عرض الطاولة القياسي: 65 سم
              </text>
            </svg>`;
        }

        return `
          <svg viewBox="0 0 540 225" class="w-full max-w-lg h-auto" xmlns="http://www.w3.org/2000/svg">
            <line x1="90" y1="20" x2="440" y2="20" stroke="#d97706" stroke-width="2" />
            <line x1="90" y1="14" x2="90" y2="26" stroke="#d97706" stroke-width="2" />
            <line x1="440" y1="14" x2="440" y2="26" stroke="#d97706" stroke-width="2" />
            <rect x="180" y="7" width="170" height="21" rx="6" fill="#fffbeb" stroke="#f59e0b" stroke-width="1" />
            <text x="265" y="21" text-anchor="middle" fill="#92400e" font-size="12" font-weight="800">
              الضلع الأول: ${len1} سم
            </text>

            <polygon
              points="90,36 440,36 440,185 368,185 368,92 90,92"
              fill="#e2e8f0"
              stroke="#1e293b"
              stroke-width="2.5"
              stroke-linejoin="round"
            />

            <line x1="368" y1="36" x2="368" y2="92" stroke="#64748b" stroke-width="1.5" stroke-dasharray="4,3" />
            <text x="404" y="68" text-anchor="middle" fill="#334155" font-size="10.5" font-weight="800">
              65×65
            </text>

            <line x1="72" y1="36" x2="72" y2="92" stroke="#0f172a" stroke-width="2" />
            <line x1="66" y1="36" x2="78" y2="36" stroke="#0f172a" stroke-width="2" />
            <line x1="66" y1="92" x2="78" y2="92" stroke="#0f172a" stroke-width="2" />
            <text x="36" y="68" text-anchor="middle" fill="#0f172a" font-size="11.5" font-weight="800">
              عرض 65 سم
            </text>

            <line x1="462" y1="36" x2="462" y2="185" stroke="#d97706" stroke-width="2" />
            <line x1="456" y1="36" x2="468" y2="36" stroke="#d97706" stroke-width="2" />
            <line x1="456" y1="185" x2="468" y2="185" stroke="#d97706" stroke-width="2" />
            <text x="502" y="105" text-anchor="middle" fill="#92400e" font-size="11.5" font-weight="800">
              الضلع الثاني
            </text>
            <text x="502" y="122" text-anchor="middle" fill="#92400e" font-size="12" font-weight="800">
              ${len2} سم
            </text>

            <line x1="368" y1="199" x2="440" y2="199" stroke="#0f172a" stroke-width="2" />
            <line x1="368" y1="193" x2="368" y2="205" stroke="#0f172a" stroke-width="2" />
            <line x1="440" y1="193" x2="440" y2="205" stroke="#0f172a" stroke-width="2" />
            <text x="404" y="218" text-anchor="middle" fill="#0f172a" font-size="11.5" font-weight="800">
              العرض: 65 سم
            </text>

            <text x="215" y="142" text-anchor="middle" fill="#475569" font-size="11.5" font-weight="700">
              شكل حرف L • عرض الطاولة 65 سم
            </text>
          </svg>`;
      }

      // =====================================================================
      // الحفظ المحلي والربط السحابي مع حساب جيميل (Apps Script)
      // =====================================================================
      function getSnapshot() {
        return {
          shape: state.shape,
          manualStands: state.manualStands,
          granites: state.granites,
          works: state.works,
          stones: state.stones,
          stoneRows: state.stoneRows,
          extras: state.extras,
          invoices: state.invoices,
          incoming: state.incoming,
          cashTxs: state.cashTxs,
          stoneForm: {
            stCustName: $('stCustName').value,
            stCustPhone: $('stCustPhone').value,
            stInvDate: $('stInvDate').value,
            stInvNo: $('stInvNo').value,
            stPaidFirst: $('stPaidFirst').value,
          },
          sinkForm: {
            len1: $('len1').value,
            len2: $('len2').value,
            selGranite: $('selGranite').value,
            selWork: $('selWork').value,
            selSkirt: $('selSkirt').value,
            selWall: $('selWall').value,
            inpStands: $('inpStands').value,
            inpLegs: $('inpLegs').value,
            chkBase: $('chkBase').checked,
            chkCut: $('chkCut').checked,
            chkSink: $('chkSink').checked,
            inpSinkPrice: $('inpSinkPrice').value,
            invCustomer: $('invCustomer').value,
            invCustPhone: $('invCustPhone').value,
            invDate: $('invDate').value,
            invNumber: $('invNumber').value,
            invPaidFirst: $('invPaidFirst').value,
          },
        };
      }

      function saveCloudConfig() {
        try {
          localStorage.setItem(CLOUD_CFG_KEY, JSON.stringify(state.cloud));
        } catch (e) {
          // تجاهل
        }
        updateCloudUI();
      }

      function loadCloudConfig() {
        try {
          const raw = localStorage.getItem(CLOUD_CFG_KEY);
          if (!raw) return;
          const cfg = JSON.parse(raw);
          if (cfg && typeof cfg === 'object') {
            state.cloud.url = String(cfg.url || '').trim();
            state.cloud.token = String(cfg.token || '').trim();
            state.cloud.autoSync = Boolean(cfg.autoSync);
            state.cloud.lastSync = String(cfg.lastSync || '');
          }
        } catch (e) {
          // تجاهل
        }
        $('gsWebAppUrl').value = state.cloud.url;
        $('gsSecretToken').value = state.cloud.token;
        $('gsAutoSync').checked = state.cloud.autoSync;
        updateCloudUI();
      }

      function updateCloudUI() {
        const badge = $('gmailSyncBadge');
        const statusText = $('cloudStatusText');
        const configured = Boolean(state.cloud.url && state.cloud.token);

        if (badge) {
          badge.textContent = configured
            ? state.cloud.autoSync
              ? 'جيميل: مرتبط (تلقائي)'
              : 'جيميل: مرتبط'
            : 'جيميل: غير مرتبط';
          badge.className =
            'text-xs px-3 py-1 rounded-full font-semibold border ' +
            (configured
              ? 'bg-emerald-950 border-emerald-500 text-emerald-300'
              : 'bg-slate-800 border-slate-600 text-slate-300');
        }

        if (statusText) {
          statusText.textContent = state.cloud.lastSync
            ? `آخر مزامنة: ${state.cloud.lastSync}`
            : configured
            ? 'جاهز للمزامنة مع جيميل'
            : 'آخر مزامنة: لم تتم بعد';
        }
      }

      function scheduleAutoCloudSync() {
        if (!state.cloud.autoSync || !state.cloud.url || !state.cloud.token) return;
        if (cloudSyncTimer) clearTimeout(cloudSyncTimer);
        cloudSyncTimer = setTimeout(() => {
          pushSnapshotToGmail(true);
        }, 1200);
      }

      async function pushSnapshotToGmail(silent) {
        const url = (state.cloud.url || '').trim();
        const token = (state.cloud.token || '').trim();
        if (!url || !token) {
          if (!silent) showNotice('يرجى إدخال رابط Google Apps Script ورمز الأمان أولاً.', true);
          return;
        }

        try {
          const endpoint = `${url}${url.includes('?') ? '&' : '?'}token=${encodeURIComponent(token)}`;
          const res = await fetch(endpoint, {
            method: 'POST',
            headers: { 'Content-Type': 'text/plain;charset=utf-8' },
            body: JSON.stringify({ payload: getSnapshot() }),
          });
          const data = await res.json();
          if (!data || !data.ok) {
            throw new Error((data && data.error) || 'فشل الحفظ السحابي');
          }
          state.cloud.lastSync = new Date().toLocaleTimeString('ar-SY');
          saveCloudConfig();
          if (!silent) showNotice('تم رفع النسخة وحفظها في حساب الجيميل (Drive) بنجاح.');
        } catch (err) {
          if (!silent) {
            showNotice('تعذر الرفع إلى جيميل: تأكد من الرابط ورمز الأمان وصلاحيات النشر.', true);
          }
        }
      }

      async function pullSnapshotFromGmail() {
        const url = (state.cloud.url || '').trim();
        const token = (state.cloud.token || '').trim();
        if (!url || !token) {
          showNotice('يرجى إدخال رابط Google Apps Script ورمز الأمان أولاً.', true);
          return;
        }

        try {
          const endpoint = `${url}${url.includes('?') ? '&' : '?'}token=${encodeURIComponent(token)}`;
          const res = await fetch(endpoint, { method: 'GET' });
          const data = await res.json();
          if (data && data.ok === false) {
            throw new Error(data.error || 'فشل الجلب');
          }
          if (!data || !data.payload) {
            showNotice('لا توجد نسخة محفوظة في حساب الجيميل بعد.', true);
            return;
          }
          applySnapshot(data.payload);
          saveToStorage(false);
          state.cloud.lastSync = new Date().toLocaleTimeString('ar-SY');
          saveCloudConfig();
          showNotice('تم سحب أحدث نسخة من حساب الجيميل وتحديث البرنامج.');
        } catch (err) {
          showNotice('تعذر السحب من جيميل: تحقق من الرابط ورمز الأمان.', true);
        }
      }

      function saveToStorage(triggerCloud = true) {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(getSnapshot()));
        } catch (e) {
          // تجاهل
        }
        if (triggerCloud) scheduleAutoCloudSync();
      }

      function applySnapshot(data) {
        if (!data || typeof data !== 'object') return;

        if (Array.isArray(data.granites) && data.granites.length) {
          state.granites = data.granites
            .filter((g) => g && typeof g.n === 'string' && g.n.trim() && !isNaN(parseFloat(g.p)))
            .map((g) => ({ n: g.n.trim(), p: Math.max(0, parseFloat(g.p)) }));
        }
        if (!state.granites.length) state.granites = DEFAULT_GRANITES.map((x) => ({ ...x }));

        if (Array.isArray(data.works) && data.works.length) {
          state.works = data.works
            .filter((w) => w && typeof w.n === 'string' && w.n.trim() && !isNaN(parseFloat(w.p)))
            .map((w) => ({ n: w.n.trim(), p: Math.max(0, parseFloat(w.p)) }));
        }
        if (!state.works.length) state.works = DEFAULT_WORKS.map((x) => ({ ...x }));

        if (Array.isArray(data.stones) && data.stones.length) {
          state.stones = data.stones
            .filter((s) => s && typeof s.n === 'string' && s.n.trim() && !isNaN(parseFloat(s.p)))
            .map((s) => ({
              n: s.n.trim(),
              u: s.u === 'lm' ? 'lm' : 'sqm',
              p: Math.max(0, parseFloat(s.p)),
            }));
        }
        if (!state.stones.length) state.stones = DEFAULT_STONES.map((x) => ({ ...x }));

        if (Array.isArray(data.stoneRows)) {
          state.stoneRows = data.stoneRows.map((r) => ({
            name: String(r.name || ''),
            unit: r.unit === 'lm' ? 'lm' : 'sqm',
            qty: Math.max(1, parseInt(r.qty, 10) || 1),
            len: Math.max(0, parseFloat(r.len) || 0),
            wid: Math.max(0, parseFloat(r.wid) || 0),
            price: Math.max(0, parseFloat(r.price) || 0),
          }));
        }

        if (Array.isArray(data.extras)) {
          state.extras = data.extras
            .filter((e) => e && typeof e.n === 'string' && e.n.trim())
            .map((e) => ({ n: e.n.trim(), p: Math.max(0, parseFloat(e.p) || 0) }));
        }

        if (Array.isArray(data.invoices)) {
          state.invoices = data.invoices.map((inv) => ({
            id: String(inv.id || Date.now()),
            type: inv.type === 'sink' ? 'sink' : 'stone',
            invNo: String(inv.invNo || ''),
            customer: String(inv.customer || 'زبون نقدي'),
            phone: String(inv.phone || ''),
            date: String(inv.date || todayISO()),
            total: Math.max(0, parseFloat(inv.total) || 0),
            pays: Array.isArray(inv.pays)
              ? inv.pays.map((v) => Math.max(0, parseFloat(v) || 0)).filter((v) => v > 0)
              : [],
            summaryText: String(inv.summaryText || ''),
            rawPayload: inv.rawPayload || null,
          }));
        }

        if (Array.isArray(data.incoming)) {
          state.incoming = data.incoming.map((x) => ({
            cat: x.cat === 'حجر' ? 'حجر' : 'غرانيت',
            g: String(x.g || ''),
            c: String(x.c || ''),
            tot: Math.max(0, parseFloat(x.tot) || 0),
            pays: Array.isArray(x.pays)
              ? x.pays.map((v) => Math.max(0, parseFloat(v) || 0)).filter((v) => v > 0)
              : [],
          }));
        }

        if (Array.isArray(data.cashTxs)) {
          state.cashTxs = data.cashTxs.map((tx) => ({
            id: String(tx.id || Date.now() + Math.random()),
            dir: tx.dir === 'in' ? 'in' : 'out',
            cat: String(tx.cat || ''),
            amount: Math.max(0, parseFloat(tx.amount) || 0),
            party: String(tx.party || ''),
            note: String(tx.note || ''),
            date: String(tx.date || todayISO()),
            autoLinked: Boolean(tx.autoLinked),
          }));
        }

        state.manualStands = Boolean(data.manualStands);
        refreshAllSelects();

        const sf = data.stoneForm || {};
        if (typeof sf.stCustName === 'string') $('stCustName').value = sf.stCustName;
        if (typeof sf.stCustPhone === 'string') $('stCustPhone').value = sf.stCustPhone;
        if (typeof sf.stInvDate === 'string' && sf.stInvDate) $('stInvDate').value = sf.stInvDate;
        if (typeof sf.stInvNo === 'string' && sf.stInvNo) $('stInvNo').value = sf.stInvNo;
        if (sf.stPaidFirst !== undefined) $('stPaidFirst').value = String(sf.stPaidFirst);

        const kf = data.sinkForm || {};
        if (kf.len1 !== undefined) $('len1').value = String(kf.len1);
        if (kf.len2 !== undefined) $('len2').value = String(kf.len2);
        if (kf.selGranite !== undefined && state.granites[parseInt(kf.selGranite, 10)]) {
          $('selGranite').value = String(parseInt(kf.selGranite, 10));
        }
        if (kf.selWork !== undefined && state.works[parseInt(kf.selWork, 10)]) {
          $('selWork').value = String(parseInt(kf.selWork, 10));
        }
        if (kf.selSkirt !== undefined) $('selSkirt').value = String(kf.selSkirt);
        if (kf.selWall !== undefined) $('selWall').value = String(kf.selWall);
        if (kf.inpStands !== undefined) $('inpStands').value = String(kf.inpStands);
        if (kf.inpLegs !== undefined) $('inpLegs').value = String(kf.inpLegs);
        if (typeof kf.chkBase === 'boolean') $('chkBase').checked = kf.chkBase;
        if (typeof kf.chkCut === 'boolean') $('chkCut').checked = kf.chkCut;
        if (typeof kf.chkSink === 'boolean') $('chkSink').checked = kf.chkSink;
        if (kf.inpSinkPrice !== undefined) $('inpSinkPrice').value = String(kf.inpSinkPrice);
        if (typeof kf.invCustomer === 'string') $('invCustomer').value = kf.invCustomer;
        if (typeof kf.invCustPhone === 'string') $('invCustPhone').value = kf.invCustPhone;
        if (typeof kf.invDate === 'string' && kf.invDate) $('invDate').value = kf.invDate;
        if (typeof kf.invNumber === 'string' && kf.invNumber) $('invNumber').value = kf.invNumber;
        if (kf.invPaidFirst !== undefined) $('invPaidFirst').value = String(kf.invPaidFirst);

        setShape(data.shape === 'I' ? 'I' : 'L', true, false);
        renderStoneInvoice(false);
        renderExtras();
        calcSink(false);
        renderCashBox();
        renderCustomerLedger();
        renderIncoming();
      }

      function loadFromStorage() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return false;
          applySnapshot(JSON.parse(raw));
          return true;
        } catch (e) {
          return false;
        }
      }

      // =====================================================================
      // التنقل بين التبويبات الستة
      // =====================================================================
      function showTab(idx) {
        state.activeTab = idx;
        ['sec0', 'sec1', 'sec2', 'sec3', 'sec4', 'sec5'].forEach((secId, i) => {
          const sec = $(secId);
          const btn = $('tabBtn' + i);
          const isActive = i === idx;
          if (sec) sec.classList.toggle('hidden', !isActive);
          if (btn) {
            btn.classList.toggle('bg-[#d97706]', isActive);
            btn.classList.toggle('text-white', isActive);
            btn.classList.toggle('shadow-sm', isActive);
            btn.classList.toggle('bg-slate-700', !isActive);
            btn.classList.toggle('text-slate-100', !isActive);
          }
        });
      }

      // =====================================================================
      // إدارة الصندوق وحركة النقد
      // =====================================================================
      function populateCashCategories() {
        const dir = $('cashDir').value;
        const list = dir === 'in' ? CASH_IN_CATS : CASH_OUT_CATS;
        $('cashCategory').innerHTML = list
          .map((c) => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`)
          .join('');
      }

      function recordCashTransaction(dir, cat, amount, party, note, date, autoLinked) {
        const val = Math.max(0, parseFloat(amount) || 0);
        if (val <= 0) return;
        state.cashTxs.unshift({
          id: 'tx_' + Date.now() + '_' + Math.floor(Math.random() * 1000),
          dir: dir === 'in' ? 'in' : 'out',
          cat: String(cat || ''),
          amount: val,
          party: String(party || ''),
          note: String(note || ''),
          date: String(date || todayISO()),
          autoLinked: Boolean(autoLinked),
        });
        renderCashBox();
      }

      function renderCashBox() {
        let totalIn = 0;
        let totalOut = 0;

        state.cashTxs.forEach((tx) => {
          if (tx.dir === 'in') totalIn += tx.amount;
          else totalOut += tx.amount;
        });

        const net = totalIn - totalOut;
        $('cashTotalIn').textContent = `$${totalIn.toFixed(2)}`;
        $('cashTotalOut').textContent = `$${totalOut.toFixed(2)}`;
        $('cashNetBalance').textContent = `$${net.toFixed(2)}`;
        $('headerCashBalance').textContent = `$${net.toFixed(2)}`;

        const filter = $('cashFilter').value;
        const filtered = state.cashTxs
          .map((tx, idx) => ({ tx, idx }))
          .filter(({ tx }) => {
            if (filter === 'in' && tx.dir !== 'in') return false;
            if (filter === 'out' && tx.dir !== 'out') return false;
            return true;
          });

        if (!filtered.length) {
          $('cashTxList').innerHTML =
            '<div class="text-sm text-slate-500 py-4 text-center">لا توجد حركات نقدية مسجلة في الصندوق بعد.</div>';
          return;
        }

        $('cashTxList').innerHTML = filtered
          .map(({ tx, idx }) => {
            const isIn = tx.dir === 'in';
            const badgeClass = isIn
              ? 'bg-green-100 text-green-800 border border-green-300'
              : 'bg-red-100 text-red-800 border border-red-300';
            const badgeText = isIn ? 'وارد صندوق (+)' : 'صادر / مصروف (-)';
            const amountColor = isIn ? 'text-green-600' : 'text-red-600';
            const sign = isIn ? '+' : '-';

            return `
              <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex flex-wrap items-center justify-between gap-3">
                <div class="space-y-1">
                  <div class="flex flex-wrap items-center gap-2">
                    <span class="text-xs px-2.5 py-0.5 rounded-full font-extrabold ${badgeClass}">
                      ${badgeText}
                    </span>
                    <strong class="text-xs sm:text-sm font-extrabold text-slate-900">${escapeHtml(tx.cat)}</strong>
                    <span class="text-xs text-slate-400">• ${escapeHtml(tx.date)}</span>
                    ${tx.autoLinked ? '<span class="text-[11px] bg-slate-200 text-slate-700 px-2 py-0.5 rounded font-semibold">مرحل تلقائياً</span>' : ''}
                  </div>
                  <div class="text-xs sm:text-sm text-slate-700">
                    ${tx.party ? `<span class="font-bold text-slate-900">${escapeHtml(tx.party)}:</span> ` : ''}
                    ${escapeHtml(tx.note || '-')}
                  </div>
                </div>

                <div class="flex items-center gap-3 mr-auto">
                  <strong class="text-base sm:text-lg font-extrabold ${amountColor}" dir="ltr">
                    ${sign}$${tx.amount.toFixed(2)}
                  </strong>
                  <button
                    type="button"
                    data-del-tx="${idx}"
                    class="px-2.5 py-1 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold cursor-pointer"
                  >
                    حذف
                  </button>
                </div>
              </div>`;
          })
          .join('');
      }

      // =====================================================================
      // القسم 1: حاسبة الحجر والمترية
      // =====================================================================
      function computeStoneRowMetrics(row) {
        const qty = Math.max(1, parseInt(row.qty, 10) || 1);
        const len = Math.max(0, parseFloat(row.len) || 0);
        const wid = Math.max(0, parseFloat(row.wid) || 0);
        const price = Math.max(0, parseFloat(row.price) || 0);

        const measure = row.unit === 'lm' ? (len / 100) * qty : (len / 100) * (wid / 100) * qty;
        return { measure, total: measure * price };
      }

      function updateStoneLinePreview() {
        const unit = $('stoneUnitType').value;
        $('stoneWidthWrap').classList.toggle('opacity-40', unit === 'lm');
        $('stoneWidth').disabled = unit === 'lm';

        const tempRow = {
          unit,
          qty: $('stoneQty').value,
          len: $('stoneLength').value,
          wid: $('stoneWidth').value,
          price: $('stonePrice').value,
        };
        const { measure, total } = computeStoneRowMetrics(tempRow);
        const unitLabel = unit === 'lm' ? 'م.ط' : 'م²';
        $('stoneLinePreviewQty').textContent = `${measure.toFixed(3)} ${unitLabel}`;
        $('stoneLinePreviewTot').textContent = `$${total.toFixed(2)}`;
      }

      function resetStoneFormInputs() {
        state.editingStoneIdx = -1;
        $('stoneEditBadge').classList.add('hidden');
        $('btnCancelStoneEdit').classList.add('hidden');
        $('btnAddStoneRow').textContent = '+ إضافة السطر للفاتورة';
        $('stoneQty').value = '1';
        updateStoneLinePreview();
      }

      function renderStoneInvoice(shouldSave = true) {
        const noVal = ($('stInvNo').value || '').trim() || 'ST-1001';
        const dateVal = ($('stInvDate').value || '').trim() || todayISO();
        const custVal = ($('stCustName').value || '').trim() || 'زبون نقدي';
        const phoneVal = ($('stCustPhone').value || '').trim() || '-';

        $('stMetaNo').textContent = noVal;
        $('stMetaDate').textContent = dateVal;
        $('stMetaCust').textContent = custVal;
        $('stMetaPhone').textContent = phoneVal;

        let totalSqm = 0;
        let totalLm = 0;
        let grandTotal = 0;

        if (!state.stoneRows.length) {
          $('stoneRowsBody').innerHTML = `
            <tr>
              <td colspan="8" class="py-4 text-center text-slate-400 text-xs sm:text-sm">
                لم يتم إضافة أي قياسات حجر بعد. أضف أول سطر من النموذج أعلاه.
              </td>
            </tr>`;
        } else {
          $('stoneRowsBody').innerHTML = state.stoneRows
            .map((r, i) => {
              const { measure, total } = computeStoneRowMetrics(r);
              if (r.unit === 'lm') totalLm += measure;
              else totalSqm += measure;
              grandTotal += total;

              const dimText = r.unit === 'lm' ? `${r.len} سم (طولي)` : `${r.len} × ${r.wid} سم`;
              const unitText = r.unit === 'lm' ? 'م.ط' : 'م²';

              return `
                <tr class="hover:bg-slate-50/80">
                  <td class="py-2 px-2 font-bold text-slate-500">${i + 1}</td>
                  <td class="py-2 px-2 font-bold text-slate-800">${escapeHtml(r.name)}</td>
                  <td class="py-2 px-2 text-slate-600">${dimText}</td>
                  <td class="py-2 px-2 font-semibold text-slate-800">${r.qty}</td>
                  <td class="py-2 px-2 font-bold text-[#d97706]">${measure.toFixed(3)} ${unitText}</td>
                  <td class="py-2 px-2 text-slate-700">$${r.price.toFixed(2)}</td>
                  <td class="py-2 px-2 text-left font-extrabold text-slate-900">$${total.toFixed(2)}</td>
                  <td class="no-print py-2 px-2 text-left whitespace-nowrap">
                    <button
                      type="button"
                      data-st-edit="${i}"
                      class="px-2 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 text-amber-900 text-xs font-bold cursor-pointer ml-1"
                    >
                      تعديل
                    </button>
                    <button
                      type="button"
                      data-st-del="${i}"
                      class="px-2 py-1 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold cursor-pointer"
                    >
                      حذف
                    </button>
                  </td>
                </tr>`;
            })
            .join('');
        }

        const paidFirst = Math.max(0, parseFloat($('stPaidFirst').value) || 0);
        const remaining = Math.max(0, grandTotal - paidFirst);

        $('stSumSqm').textContent = `${totalSqm.toFixed(3)} م²`;
        $('stSumLm').textContent = `${totalLm.toFixed(3)} م.ط`;
        $('stSumPaid').textContent = `$${paidFirst.toFixed(2)}`;
        $('stSumRem').textContent = `$${remaining.toFixed(2)}`;
        $('stGrandTot').textContent = `$${grandTotal.toFixed(2)}`;

        if (shouldSave) saveToStorage(true);
        return { totalSqm, totalLm, grandTotal, paidFirst, remaining };
      }

      function buildStoneInvoiceText() {
        const noVal = $('stMetaNo').textContent;
        const dateVal = $('stMetaDate').textContent;
        const custVal = $('stMetaCust').textContent;
        const phoneVal = $('stMetaPhone').textContent;
        const { totalSqm, totalLm, grandTotal, paidFirst, remaining } = renderStoneInvoice(false);

        const lines = state.stoneRows.map((r, i) => {
          const { measure, total } = computeStoneRowMetrics(r);
          const u = r.unit === 'lm' ? 'م.ط' : 'م²';
          const dims = r.unit === 'lm' ? `${r.len}سم` : `${r.len}×${r.wid}سم`;
          return `${i + 1}. ${r.name} (${dims} × ${r.qty}) = ${measure.toFixed(3)} ${u} × $${r.price.toFixed(2)} = $${total.toFixed(2)}`;
        });

        return [
          `🏛️ *${WORKSHOP_NAME}*`,
          `📞 للاستفسار: ${WORKSHOP_PHONE}`,
          `━━━━━━━━━━━━━━━━━━━━`,
          `🪨 *فاتورة مبيعات حجر* (${noVal})`,
          `التاريخ: ${dateVal}`,
          `الزبون: ${custVal}${phoneVal !== '-' ? ' | هاتف: ' + phoneVal : ''}`,
          `━━━━━━━━━━━━━━━━━━━━`,
          ...(lines.length ? lines : ['(لا توجد بنود)']),
          `━━━━━━━━━━━━━━━━━━━━`,
          `إجمالي المربع: ${totalSqm.toFixed(3)} م² | إجمالي الطولي: ${totalLm.toFixed(3)} م.ط`,
          `💰 *الإجمالي الكلي: $${grandTotal.toFixed(2)}*`,
          `المدفوع: $${paidFirst.toFixed(2)} | المتبقي: $${remaining.toFixed(2)}`,
        ].join('\n');
      }

      // =====================================================================
      // القسم 2: حاسبة مجالي الغرانيت
      // =====================================================================
      function setShape(newShape, preserveStands, shouldSave = true) {
        state.shape = newShape;
        if (!preserveStands) state.manualStands = false;

        const isL = newShape === 'L';
        $('btnShapeL').className =
          'p-3 rounded-xl border-2 text-sm font-bold transition-all cursor-pointer text-right ' +
          (isL
            ? 'border-[#d97706] bg-amber-50/80 text-amber-900'
            : 'border-slate-200 bg-white hover:border-slate-300 text-slate-700');

        $('btnShapeI').className =
          'p-3 rounded-xl border-2 text-sm font-bold transition-all cursor-pointer text-right ' +
          (!isL
            ? 'border-[#d97706] bg-amber-50/80 text-amber-900'
            : 'border-slate-200 bg-white hover:border-slate-300 text-slate-700');

        $('wrapLen2').classList.toggle('hidden', !isL);
        $('lblLen1').textContent = isL ? 'طول الضلع الأول (سم)' : 'طول المجلى الكامل (سم)';
        calcSink(shouldSave);
      }

      function renderExtras() {
        if (!state.extras.length) {
          $('exList').innerHTML = '<div class="text-xs text-slate-400">لا توجد إضافات مخصصة حالياً.</div>';
          return;
        }
        $('exList').innerHTML = state.extras
          .map(
            (e, i) => `
            <div class="flex items-center justify-between gap-2 px-3 py-2 rounded-xl bg-slate-50 border border-slate-200 text-xs sm:text-sm">
              <div>
                <strong class="text-slate-800">${escapeHtml(e.n)}</strong>
                <span class="text-slate-600 mr-2 font-bold">$${Number(e.p).toFixed(2)}</span>
              </div>
              <button
                type="button"
                data-dex="${i}"
                class="px-2.5 py-1 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold cursor-pointer transition"
              >
                حذف
              </button>
            </div>`
          )
          .join('');
      }

      function calcSink(shouldSave = true) {
        const l1 = Math.max(0, parseFloat($('len1').value) || 0);
        const l2 = state.shape === 'L' ? Math.max(0, parseFloat($('len2').value) || 0) : 0;

        const gIdx = parseInt($('selGranite').value, 10) || 0;
        const wIdx = parseInt($('selWork').value, 10) || 0;
        const granite = state.granites[gIdx] || { n: '', p: 0 };
        const work = state.works[wIdx] || { n: '', p: 0 };

        const rawLen = state.shape === 'L' ? l1 + l2 : l1;
        const netLen = state.shape === 'L' ? Math.max(0, rawLen - 65) : rawLen;
        const topSqm = (netLen / 100) * 0.65;
        const tableWorkCost = (Math.max(0, rawLen - 120) / 100) * work.p;

        const skirtWidth = parseInt($('selSkirt').value, 10) || 0;
        const wallSides = parseInt($('selWall').value, 10) || 0;
        const skirtLen = skirtWidth > 0 ? rawLen + wallSides * 65 : 0;
        const skirtSqm = (skirtLen / 100) * (skirtWidth / 100);
        const skirtWorkCost = (skirtLen / 100) * (skirtWidth === 10 ? 4 : 2);

        const hasBase = $('chkBase').checked;
        const baseLen = hasBase ? Math.max(0, rawLen - 110) : 0;
        const baseSqm = (baseLen / 100) * 0.1;
        const mirrorSqm = (baseLen / 100) * 0.07;
        const baseWorkCost = (baseLen / 100) * 2;

        if (!state.manualStands) {
          $('inpStands').value = String(Math.floor(rawLen / 85));
        }
        const standsCount = Math.max(0, parseInt($('inpStands').value, 10) || 0);
        const standsCost = standsCount * 7;
        const standsSqm = standsCount * 0.9 * 0.04;

        const legsCount = Math.max(0, parseInt($('inpLegs').value, 10) || 0);
        const legsSqm = legsCount * 1.0 * 0.65;
        const legsWorkCost = legsCount * 0.65 * 3;

        const cutCost = $('chkCut').checked ? 10 : 0;
        const sinkCost = $('chkSink').checked ? Math.max(0, parseFloat($('inpSinkPrice').value) || 0) : 0;
        const extrasCost = state.extras.reduce((sum, item) => sum + item.p, 0);

        const totalSqm = topSqm + skirtSqm + baseSqm + mirrorSqm + standsSqm + legsSqm;
        const graniteCost = totalSqm * granite.p;
        const miscCost = cutCost + sinkCost + extrasCost;

        const grandTotal =
          graniteCost +
          tableWorkCost +
          skirtWorkCost +
          baseWorkCost +
          standsCost +
          legsWorkCost +
          miscCost;

        const invNoVal = ($('invNumber').value || '').trim() || 'GR-1001';
        const invDateVal = ($('invDate').value || '').trim() || todayISO();
        const invCustVal = ($('invCustomer').value || '').trim() || 'زبون نقدي';
        const shapeLabel = state.shape === 'L' ? 'حرف L (عرض 65 سم)' : 'مستقيم (عرض 65 سم)';

        $('metaInvNo').textContent = invNoVal;
        $('metaInvDate').textContent = invDateVal;
        $('metaInvCustomer').textContent = invCustVal;
        $('metaGraniteName').textContent = `${granite.n || '-'} (${granite.p}$/م²)`;
        $('metaShapeName').textContent = shapeLabel;

        $('sinkDiagramBox').innerHTML = buildSinkDiagramSVG(state.shape, l1, l2);

        $('sumRaw').textContent = `${rawLen} سم`;
        $('sumNet').textContent = `${netLen} سم`;
        $('sumSqm').textContent = `${totalSqm.toFixed(3)} م²`;

        $('invBody').innerHTML = `
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">غرانيت (${totalSqm.toFixed(3)} م² × $${granite.p})</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${graniteCost.toFixed(2)}</td>
          </tr>
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">مصانعة الطاولة (${escapeHtml(work.n)})</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${tableWorkCost.toFixed(2)}</td>
          </tr>
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">مصانعة النعلة</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${skirtWorkCost.toFixed(2)}</td>
          </tr>
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">مصانعة الطبة (مرايا بلا مصانعة)</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${baseWorkCost.toFixed(2)}</td>
          </tr>
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">الوقافات (${standsCount} × 7$)</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${standsCost.toFixed(2)}</td>
          </tr>
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">مصانعة القوائم (${legsCount})</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${legsWorkCost.toFixed(2)}</td>
          </tr>
          <tr>
            <td class="py-1.5 px-2 text-slate-800 font-semibold">فتحة جرن + جرن + إضافات</td>
            <td class="py-1.5 px-2 text-left font-bold text-slate-900">$${miscCost.toFixed(2)}</td>
          </tr>`;

        const paidFirst = Math.max(0, parseFloat($('invPaidFirst').value) || 0);
        const remaining = Math.max(0, grandTotal - paidFirst);

        $('sinkSumPaid').textContent = `$${paidFirst.toFixed(2)}`;
        $('sinkSumRem').textContent = `$${remaining.toFixed(2)}`;
        $('grandTot').textContent = `$${grandTotal.toFixed(2)}`;

        if (shouldSave) saveToStorage(true);
        return { l1, l2, rawLen, netLen, totalSqm, grandTotal, paidFirst, remaining };
      }

      function buildSinkInvoiceText() {
        const invNo = $('metaInvNo').textContent;
        const invDate = $('metaInvDate').textContent;
        const invCust = $('metaInvCustomer').textContent;
        const phoneVal = ($('invCustPhone').value || '').trim();
        const gName = $('metaGraniteName').textContent;
        const sName = $('metaShapeName').textContent;
        const { l1, l2, rawLen, netLen, totalSqm, grandTotal, paidFirst, remaining } = calcSink(false);

        const dimsLine =
          state.shape === 'L'
            ? `القياسات: الضلع الأول ${l1} سم × الضلع الثاني ${l2} سم (العرض: 65 سم)`
            : `القياسات: الطول ${l1} سم × العرض 65 سم`;

        const rowLines = Array.from($('invBody').querySelectorAll('tr')).map((tr) => {
          const cols = tr.querySelectorAll('td');
          return `• ${cols[0].textContent.trim()}: ${cols[1].textContent.trim()}`;
        });

        const extrasLines = state.extras.map((ex) => `  - ${ex.n}: $${Number(ex.p).toFixed(2)}`);

        return [
          `🏛️ *${WORKSHOP_NAME}*`,
          `📞 للاستفسار: ${WORKSHOP_PHONE}`,
          `━━━━━━━━━━━━━━━━━━━━`,
          `✨ *فاتورة مجلى غرانيت* (${invNo})`,
          `التاريخ: ${invDate}`,
          `الزبون: ${invCust}${phoneVal ? ' | هاتف: ' + phoneVal : ''}`,
          `━━━━━━━━━━━━━━━━━━━━`,
          `نوع الغرانيت: ${gName}`,
          `شكل المجلى: ${sName}`,
          dimsLine,
          `الطول الخام: ${rawLen} سم | الصافي: ${netLen} سم`,
          `إجمالي الغرانيت: ${totalSqm.toFixed(3)} م²`,
          `━━━━━━━━━━━━━━━━━━━━`,
          ...rowLines,
          ...(extrasLines.length ? [`إضافات مخصصة:`, ...extrasLines] : []),
          `━━━━━━━━━━━━━━━━━━━━`,
          `💰 *الإجمالي النهائي: $${grandTotal.toFixed(2)}*`,
          `المدفوع: $${paidFirst.toFixed(2)} | المتبقي: $${remaining.toFixed(2)}`,
        ].join('\n');
      }

      // =====================================================================
      // القسم 4: سجل فواتير الزبائن والأقساط
      // =====================================================================
      function renderCustomerLedger() {
        const query = ($('ledSearchInput').value || '').trim().toLowerCase();
        const filterType = $('ledFilterType').value;

        let allSales = 0;
        let allPaid = 0;
        let allRem = 0;

        state.invoices.forEach((inv) => {
          const paid = inv.pays.reduce((a, b) => a + b, 0);
          const rem = Math.max(0, inv.total - paid);
          allSales += inv.total;
          allPaid += paid;
          allRem += rem;
        });

        $('ledTotalSales').textContent = `$${allSales.toFixed(2)}`;
        $('ledTotalPaid').textContent = `$${allPaid.toFixed(2)}`;
        $('ledTotalRem').textContent = `$${allRem.toFixed(2)}`;

        const filtered = state.invoices
          .map((inv, idx) => ({ inv, idx }))
          .filter(({ inv }) => {
            const paid = inv.pays.reduce((a, b) => a + b, 0);
            const rem = Math.max(0, inv.total - paid);

            if (filterType === 'stone' && inv.type !== 'stone') return false;
            if (filterType === 'sink' && inv.type !== 'sink') return false;
            if (filterType === 'unpaid' && rem <= 0.009) return false;

            if (query) {
              const hay = `${inv.customer} ${inv.phone} ${inv.invNo}`.toLowerCase();
              if (!hay.includes(query)) return false;
            }
            return true;
          });

        $('ledCountBadge').textContent = `${filtered.length} فاتورة`;

        if (!filtered.length) {
          $('custLedgerList').innerHTML =
            '<div class="text-sm text-slate-500 py-4 text-center">لا توجد فواتير مطابقة للبحث أو لم يتم حفظ أي فاتورة زبون بعد.</div>';
          return;
        }

        $('custLedgerList').innerHTML = filtered
          .map(({ inv, idx }) => {
            const paid = inv.pays.reduce((a, b) => a + b, 0);
            const rem = Math.max(0, inv.total - paid);
            const isStone = inv.type === 'stone';
            const badgeClass = isStone
              ? 'bg-slate-800 text-amber-300'
              : 'bg-amber-100 text-amber-900 border border-amber-300';
            const badgeLabel = isStone ? 'فاتورة حجر' : 'مجلى غرانيت';

            return `
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
                <div class="flex flex-wrap items-start justify-between gap-2">
                  <div>
                    <div class="flex flex-wrap items-center gap-2">
                      <span class="text-xs px-2.5 py-0.5 rounded-full font-extrabold ${badgeClass}">
                        ${badgeLabel}
                      </span>
                      <span class="text-xs font-bold text-slate-500">${escapeHtml(inv.invNo)}</span>
                      <span class="text-xs text-slate-400">• ${escapeHtml(inv.date)}</span>
                    </div>
                    <div class="text-sm sm:text-base font-extrabold text-slate-900 mt-1">
                      ${escapeHtml(inv.customer)}
                      ${inv.phone ? `<span class="text-xs font-semibold text-slate-500 mr-2">(${escapeHtml(inv.phone)})</span>` : ''}
                    </div>
                  </div>

                  <div class="flex flex-wrap items-center gap-1.5">
                    <button
                      type="button"
                      data-led-view="${idx}"
                      class="px-2.5 py-1 rounded-lg bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold cursor-pointer"
                    >
                      عرض / طباعة
                    </button>
                    <button
                      type="button"
                      data-led-del="${idx}"
                      class="px-2.5 py-1 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold cursor-pointer"
                    >
                      حذف
                    </button>
                  </div>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs bg-white p-2.5 rounded-lg border border-slate-200/70">
                  <div>
                    <span class="text-slate-500 block">المبلغ الكلي</span>
                    <strong class="text-slate-900 font-extrabold">$${inv.total.toFixed(2)}</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 block">المدفوع</span>
                    <strong class="text-green-600 font-extrabold">$${paid.toFixed(2)}</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 block">المتبقي</span>
                    <strong class="${rem > 0 ? 'text-red-600' : 'text-slate-500'} font-extrabold">$${rem.toFixed(2)}</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 block">عدد الدفعات</span>
                    <strong class="text-slate-800 font-extrabold">${inv.pays.length}</strong>
                  </div>
                </div>

                <div class="flex items-center gap-2">
                  <input
                    type="number"
                    id="custPayInp_${idx}"
                    min="0"
                    step="any"
                    placeholder="تسجيل دفعة جديدة من الزبون (تُضاف للصندوق) ($)"
                    class="flex-1 px-3 py-2 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-green-600"
                  />
                  <button
                    type="button"
                    data-led-pay="${idx}"
                    class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white text-xs sm:text-sm font-bold cursor-pointer shrink-0"
                  >
                    + تسجيل دفعة
                  </button>
                </div>
              </div>`;
          })
          .join('');
      }

      // =====================================================================
      // القسم 5: البضاعة الداخلة / الموردون
      // =====================================================================
      function renderIncoming() {
        if (!state.incoming.length) {
          $('incList').innerHTML =
            '<div class="text-sm text-slate-500 py-2">لا توجد قيود بضاعة داخلة مسجلة بعد.</div>';
          return;
        }

        $('incList').innerHTML = state.incoming
          .map((item, i) => {
            const paid = item.pays.reduce((acc, v) => acc + v, 0);
            const rem = Math.max(0, item.tot - paid);
            const isStone = item.cat === 'حجر';
            const catClass = isStone
              ? 'bg-slate-800 text-amber-300'
              : 'bg-amber-100 text-amber-900 border border-amber-300';

            return `
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2.5">
                <div class="flex items-start justify-between gap-2">
                  <div>
                    <div class="flex items-center gap-2 mb-1">
                      <span class="text-xs px-2.5 py-0.5 rounded-full font-extrabold ${catClass}">
                        ${escapeHtml(item.cat || 'غرانيت')}
                      </span>
                      <span class="text-sm sm:text-base font-extrabold text-slate-900">${escapeHtml(item.g)}</span>
                    </div>
                    <div class="text-xs text-slate-500 font-semibold">المركز / المورد: ${escapeHtml(item.c)}</div>
                  </div>
                  <button
                    type="button"
                    data-dinc="${i}"
                    class="px-2.5 py-1 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold cursor-pointer transition shrink-0"
                  >
                    حذف
                  </button>
                </div>

                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2 text-xs bg-white p-2.5 rounded-lg border border-slate-200/70">
                  <div>
                    <span class="text-slate-500 block">المبلغ الكلي</span>
                    <strong class="text-slate-900 font-extrabold">$${item.tot.toFixed(2)}</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 block">المدفوع</span>
                    <strong class="text-green-600 font-extrabold">$${paid.toFixed(2)}</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 block">المتبقي</span>
                    <strong class="text-red-600 font-extrabold">$${rem.toFixed(2)}</strong>
                  </div>
                  <div>
                    <span class="text-slate-500 block">عدد الدفعات</span>
                    <strong class="text-slate-800 font-extrabold">${item.pays.length}</strong>
                  </div>
                </div>

                <div class="flex items-center gap-2 pt-1">
                  <input
                    type="number"
                    id="payInp_${i}"
                    min="0"
                    step="any"
                    placeholder="قيمة دفعة جديدة للمورد (تُخصم من الصندوق) ($)"
                    class="flex-1 px-3 py-2 rounded-xl border border-slate-300 bg-white text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-green-600"
                  />
                  <button
                    type="button"
                    data-pay="${i}"
                    class="px-3.5 py-2 rounded-xl bg-green-600 hover:bg-green-700 text-white text-xs sm:text-sm font-bold cursor-pointer transition shrink-0"
                  >
                    + دفعة
                  </button>
                </div>
              </div>`;
          })
          .join('');
      }

      // =====================================================================
      // القسم 6: تحديث قوائم الأسعار
      // =====================================================================
      function refreshAllSelects() {
        const sSel = $('stonePresetSel');
        sSel.innerHTML =
          `<option value="">-- اختر صنفاً جاهزاً لتعبئة السعر --</option>` +
          state.stones
            .map(
              (s, i) =>
                `<option value="${i}">${escapeHtml(s.n)} (${s.p}$/${s.u === 'lm' ? 'م.ط' : 'م²'})</option>`
            )
            .join('');

        const gSel = $('selGranite');
        const wSel = $('selWork');
        const prevG = parseInt(gSel.value, 10) || 0;
        const prevW = parseInt(wSel.value, 10) || 0;

        gSel.innerHTML = state.granites
          .map((g, i) => `<option value="${i}">${escapeHtml(g.n)} (${g.p}$/م²)</option>`)
          .join('');

        wSel.innerHTML = state.works
          .map((w, i) => `<option value="${i}">${escapeHtml(w.n)} (${w.p}$/م)</option>`)
          .join('');

        gSel.value = state.granites[prevG] ? String(prevG) : '0';
        wSel.value = state.works[prevW] ? String(prevW) : '0';

        renderPriceTables();
      }

      function renderPriceTables() {
        const canDelS = state.stones.length > 1;
        const canDelG = state.granites.length > 1;
        const canDelW = state.works.length > 1;

        $('sList').innerHTML = state.stones
          .map(
            (s, i) => `
            <tr>
              <td class="py-2.5 pr-1 font-semibold text-slate-800">${escapeHtml(s.n)}</td>
              <td class="py-2.5 text-slate-600">${s.u === 'lm' ? 'متر طولي (م.ط)' : 'متر مربع (م²)'}</td>
              <td class="py-2.5 font-bold text-slate-800">$${s.p}</td>
              <td class="py-2.5 text-left">
                <button
                  type="button"
                  data-ds="${i}"
                  ${canDelS ? '' : 'disabled'}
                  class="px-2.5 py-1 rounded-lg text-xs font-bold ${
                    canDelS ? 'bg-red-600 hover:bg-red-700 text-white cursor-pointer' : 'bg-slate-200 text-slate-400 cursor-not-allowed'
                  }"
                >
                  حذف
                </button>
              </td>
            </tr>`
          )
          .join('');

        $('gList').innerHTML = state.granites
          .map(
            (g, i) => `
            <tr>
              <td class="py-2.5 pr-1 font-semibold text-slate-800">${escapeHtml(g.n)}</td>
              <td class="py-2.5 font-bold text-slate-800">$${g.p}</td>
              <td class="py-2.5 text-left">
                <button
                  type="button"
                  data-dg="${i}"
                  ${canDelG ? '' : 'disabled'}
                  class="px-2.5 py-1 rounded-lg text-xs font-bold ${
                    canDelG ? 'bg-red-600 hover:bg-red-700 text-white cursor-pointer' : 'bg-slate-200 text-slate-400 cursor-not-allowed'
                  }"
                >
                  حذف
                </button>
              </td>
            </tr>`
          )
          .join('');

        $('wList').innerHTML = state.works
          .map(
            (w, i) => `
            <tr>
              <td class="py-2.5 pr-1 font-semibold text-slate-800">${escapeHtml(w.n)}</td>
              <td class="py-2.5 font-bold text-slate-800">$${w.p}</td>
              <td class="py-2.5 text-left">
                <button
                  type="button"
                  data-dw="${i}"
                  ${canDelW ? '' : 'disabled'}
                  class="px-2.5 py-1 rounded-lg text-xs font-bold ${
                    canDelW ? 'bg-red-600 hover:bg-red-700 text-white cursor-pointer' : 'bg-slate-200 text-slate-400 cursor-not-allowed'
                  }"
                >
                  حذف
                </button>
              </td>
            </tr>`
          )
          .join('');
      }

      // =====================================================================
      // ربط الأحداث
      // =====================================================================
      for (let i = 0; i < 6; i++) {
        $('tabBtn' + i).addEventListener('click', () => showTab(i));
      }

      // حاسبة الحجر
      $('stonePresetSel').addEventListener('change', (e) => {
        const idx = parseInt(e.target.value, 10);
        if (!isNaN(idx) && state.stones[idx]) {
          const item = state.stones[idx];
          $('stoneItemName').value = item.n;
          $('stoneUnitType').value = item.u;
          $('stonePrice').value = String(item.p);
          updateStoneLinePreview();
        }
      });

      ['stoneUnitType', 'stoneQty', 'stoneLength', 'stoneWidth', 'stonePrice'].forEach((id) => {
        $(id).addEventListener('input', updateStoneLinePreview);
        $(id).addEventListener('change', updateStoneLinePreview);
      });

      ['stCustName', 'stCustPhone', 'stInvDate', 'stInvNo', 'stPaidFirst'].forEach((id) => {
        $(id).addEventListener('input', () => renderStoneInvoice(true));
        $(id).addEventListener('change', () => renderStoneInvoice(true));
      });

      $('btnAddStoneRow').addEventListener('click', () => {
        const name = ($('stoneItemName').value || '').trim();
        const unit = $('stoneUnitType').value === 'lm' ? 'lm' : 'sqm';
        const qty = Math.max(1, parseInt($('stoneQty').value, 10) || 1);
        const len = parseFloat($('stoneLength').value) || 0;
        const wid = unit === 'lm' ? 0 : parseFloat($('stoneWidth').value) || 0;
        const price = parseFloat($('stonePrice').value) || 0;

        if (!name) {
          showNotice('يرجى إدخال البيان أو اسم صنف الحجر.', true);
          return;
        }
        if (len <= 0 || (unit === 'sqm' && wid <= 0) || price <= 0) {
          showNotice('يرجى التأكد من إدخال قياسات وسعر أكبر من صفر.', true);
          return;
        }

        const rowObj = { name, unit, qty, len, wid, price };
        if (state.editingStoneIdx >= 0 && state.stoneRows[state.editingStoneIdx]) {
          state.stoneRows[state.editingStoneIdx] = rowObj;
          showNotice('تم تحديث السطر بنجاح.');
        } else {
          state.stoneRows.push(rowObj);
        }

        resetStoneFormInputs();
        renderStoneInvoice(true);
      });

      $('btnCancelStoneEdit').addEventListener('click', resetStoneFormInputs);

      $('stoneRowsBody').addEventListener('click', (e) => {
        const editBtn = e.target.closest('[data-st-edit]');
        if (editBtn) {
          const idx = parseInt(editBtn.getAttribute('data-st-edit'), 10);
          const r = state.stoneRows[idx];
          if (r) {
            state.editingStoneIdx = idx;
            $('stoneItemName').value = r.name;
            $('stoneUnitType').value = r.unit;
            $('stoneQty').value = String(r.qty);
            $('stoneLength').value = String(r.len);
            $('stoneWidth').value = String(r.wid || 30);
            $('stonePrice').value = String(r.price);
            $('stoneEditBadge').classList.remove('hidden');
            $('btnCancelStoneEdit').classList.remove('hidden');
            $('btnAddStoneRow').textContent = 'حفظ تعديل السطر';
            updateStoneLinePreview();
          }
          return;
        }

        const delBtn = e.target.closest('[data-st-del]');
        if (delBtn) {
          const idx = parseInt(delBtn.getAttribute('data-st-del'), 10);
          if (!isNaN(idx) && state.stoneRows[idx]) {
            state.stoneRows.splice(idx, 1);
            if (state.editingStoneIdx === idx) resetStoneFormInputs();
            renderStoneInvoice(true);
          }
        }
      });

      $('btnClearStoneRows').addEventListener('click', () => {
        state.stoneRows = [];
        resetStoneFormInputs();
        renderStoneInvoice(true);
        showNotice('تم تفريغ أسطر فاتورة الحجر.');
      });

      $('btnCopyStoneInv').addEventListener('click', () => {
        copyTextToClipboard(buildStoneInvoiceText(), 'تم نسخ نص فاتورة الحجر بنجاح.');
      });

      $('btnPrintStoneInv').addEventListener('click', () => {
        renderStoneInvoice(false);
        printSinglePageCard('stoneInvoiceCard', 'print-stone');
      });

      $('btnSaveStoneToLedger').addEventListener('click', () => {
        if (!state.stoneRows.length) {
          showNotice('أضف سطراً واحداً على الأقل في فاتورة الحجر قبل الحفظ.', true);
          return;
        }
        const { grandTotal, paidFirst } = renderStoneInvoice(false);
        const invNo = ($('stInvNo').value || '').trim() || 'ST-' + (1000 + state.invoices.length + 1);
        const customer = ($('stCustName').value || '').trim() || 'زبون نقدي';
        const phone = ($('stCustPhone').value || '').trim();
        const date = ($('stInvDate').value || '').trim() || todayISO();

        state.invoices.unshift({
          id: 'st_' + Date.now(),
          type: 'stone',
          invNo,
          customer,
          phone,
          date,
          total: grandTotal,
          pays: paidFirst > 0 ? [paidFirst] : [],
          summaryText: buildStoneInvoiceText(),
          rawPayload: {
            stoneRows: state.stoneRows.map((x) => ({ ...x })),
            stCustName: customer,
            stCustPhone: phone,
            stInvDate: date,
            stInvNo: invNo,
            stPaidFirst: paidFirst,
          },
        });

        if (paidFirst > 0) {
          recordCashTransaction(
            'in',
            'مقبوضات فاتورة مبيعات',
            paidFirst,
            customer,
            `دفعة مقدمة فاتورة حجر رقم (${invNo})`,
            date,
            true
          );
        }

        $('stInvNo').value = 'ST-' + (1001 + state.invoices.length);
        renderCustomerLedger();
        saveToStorage(true);
        showNotice(
          paidFirst > 0
            ? 'تم حفظ فاتورة الحجر وترحيل الدفعة المقدمة إلى الصندوق بنجاح.'
            : 'تم حفظ فاتورة الحجر في سجل الزبائن بنجاح.'
        );
      });

      // حاسبة المجالي
      $('btnShapeL').addEventListener('click', () => setShape('L', false, true));
      $('btnShapeI').addEventListener('click', () => setShape('I', false, true));

      [
        'len1',
        'len2',
        'selGranite',
        'selWork',
        'selSkirt',
        'selWall',
        'inpLegs',
        'chkBase',
        'chkCut',
        'chkSink',
        'inpSinkPrice',
        'invCustomer',
        'invCustPhone',
        'invDate',
        'invNumber',
        'invPaidFirst',
      ].forEach((id) => {
        $(id).addEventListener('input', () => calcSink(true));
        $(id).addEventListener('change', () => calcSink(true));
      });

      $('inpStands').addEventListener('input', () => {
        state.manualStands = true;
        calcSink(true);
      });

      $('btnAddEx').addEventListener('click', () => {
        const name = ($('exName').value || '').trim();
        const price = parseFloat($('exPrice').value);
        if (!name || isNaN(price) || price <= 0) {
          showNotice('يرجى إدخال بيان الإضافة وسعر أكبر من صفر.', true);
          return;
        }
        state.extras.push({ n: name, p: price });
        $('exName').value = '';
        $('exPrice').value = '';
        renderExtras();
        calcSink(true);
      });

      $('exList').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-dex]');
        if (!btn) return;
        const idx = parseInt(btn.getAttribute('data-dex'), 10);
        if (!isNaN(idx) && state.extras[idx]) {
          state.extras.splice(idx, 1);
          renderExtras();
          calcSink(true);
        }
      });

      $('btnCopySinkInv').addEventListener('click', () => {
        copyTextToClipboard(buildSinkInvoiceText(), 'تم نسخ نص فاتورة المجلى بنجاح.');
      });

      $('btnPrintSinkInv').addEventListener('click', () => {
        calcSink(false);
        printSinglePageCard('sinkInvoiceCard', 'print-sink');
      });

      $('btnSaveSinkToLedger').addEventListener('click', () => {
        const { l1, l2, grandTotal, paidFirst } = calcSink(false);
        if (grandTotal <= 0) {
          showNotice('إجمالي فاتورة المجلى يساوي صفراً، يرجى إدخال القياسات أولاً.', true);
          return;
        }

        const invNo = ($('invNumber').value || '').trim() || 'GR-' + (1000 + state.invoices.length + 1);
        const customer = ($('invCustomer').value || '').trim() || 'زبون نقدي';
        const phone = ($('invCustPhone').value || '').trim();
        const date = ($('invDate').value || '').trim() || todayISO();

        state.invoices.unshift({
          id: 'gr_' + Date.now(),
          type: 'sink',
          invNo,
          customer,
          phone,
          date,
          total: grandTotal,
          pays: paidFirst > 0 ? [paidFirst] : [],
          summaryText: buildSinkInvoiceText(),
          rawPayload: {
            shape: state.shape,
            manualStands: state.manualStands,
            extras: state.extras.map((x) => ({ ...x })),
            len1: String(l1),
            len2: String(l2),
            selGranite: $('selGranite').value,
            selWork: $('selWork').value,
            selSkirt: $('selSkirt').value,
            selWall: $('selWall').value,
            inpStands: $('inpStands').value,
            inpLegs: $('inpLegs').value,
            chkBase: $('chkBase').checked,
            chkCut: $('chkCut').checked,
            chkSink: $('chkSink').checked,
            inpSinkPrice: $('inpSinkPrice').value,
            invCustomer: customer,
            invCustPhone: phone,
            invDate: date,
            invNumber: invNo,
            invPaidFirst: paidFirst,
          },
        });

        if (paidFirst > 0) {
          recordCashTransaction(
            'in',
            'مقبوضات فاتورة مبيعات',
            paidFirst,
            customer,
            `دفعة مقدمة فاتورة مجلى غرانيت رقم (${invNo})`,
            date,
            true
          );
        }

        $('invNumber').value = 'GR-' + (1001 + state.invoices.length);
        renderCustomerLedger();
        saveToStorage(true);
        showNotice(
          paidFirst > 0
            ? 'تم حفظ فاتورة المجلى وترحيل الدفعة المقدمة إلى الصندوق بنجاح.'
            : 'تم حفظ فاتورة المجلى في سجل الزبائن بنجاح.'
        );
      });

      // الصندوق وحركة النقد
      $('cashDir').addEventListener('change', populateCashCategories);
      $('cashFilter').addEventListener('change', renderCashBox);

      $('btnAddCashTx').addEventListener('click', () => {
        const dir = $('cashDir').value === 'in' ? 'in' : 'out';
        const cat = $('cashCategory').value;
        const amount = parseFloat($('cashAmount').value);
        const party = ($('cashParty').value || '').trim();
        const date = ($('cashDate').value || '').trim() || todayISO();
        const note = ($('cashNote').value || '').trim();

        if (isNaN(amount) || amount <= 0) {
          showNotice('يرجى إدخال مبلغ صحيح أكبر من صفر.', true);
          return;
        }
        if (!note && !party) {
          showNotice('يرجى كتابة البيان أو اسم الجهة/الشخص.', true);
          return;
        }

        recordCashTransaction(dir, cat, amount, party, note, date, false);
        $('cashAmount').value = '';
        $('cashParty').value = '';
        $('cashNote').value = '';
        saveToStorage(true);
        showNotice(
          dir === 'in'
            ? 'تم تسجيل المبلغ الوارد وإضافته إلى رصيد الصندوق.'
            : 'تم تسجيل المصروف وخصمه من رصيد الصندوق.'
        );
      });

      $('cashTxList').addEventListener('click', (e) => {
        const delBtn = e.target.closest('[data-del-tx]');
        if (!delBtn) return;
        const idx = parseInt(delBtn.getAttribute('data-del-tx'), 10);
        if (!isNaN(idx) && state.cashTxs[idx]) {
          state.cashTxs.splice(idx, 1);
          renderCashBox();
          saveToStorage(true);
          showNotice('تم حذف الحركة النقدية وتحديث رصيد الصندوق.');
        }
      });

      // سجل فواتير الزبائن
      $('ledSearchInput').addEventListener('input', renderCustomerLedger);
      $('ledFilterType').addEventListener('change', renderCustomerLedger);

      $('custLedgerList').addEventListener('click', (e) => {
        const payBtn = e.target.closest('[data-led-pay]');
        if (payBtn) {
          const idx = parseInt(payBtn.getAttribute('data-led-pay'), 10);
          const inp = $('custPayInp_' + idx);
          const val = inp ? parseFloat(inp.value) : NaN;
          if (isNaN(val) || val <= 0) {
            showNotice('يرجى إدخال قيمة دفعة صحيحة أكبر من صفر.', true);
            return;
          }
          const inv = state.invoices[idx];
          if (inv) {
            inv.pays.push(val);
            recordCashTransaction(
              'in',
              'مقبوضات فاتورة مبيعات',
              val,
              inv.customer,
              `دفعة قسط على فاتورة (${inv.invNo})`,
              todayISO(),
              true
            );
            renderCustomerLedger();
            saveToStorage(true);
            showNotice('تم تسجيل الدفعة وإضافتها إلى مقبوضات الصندوق.');
          }
          return;
        }

        const viewBtn = e.target.closest('[data-led-view]');
        if (viewBtn) {
          const idx = parseInt(viewBtn.getAttribute('data-led-view'), 10);
          const inv = state.invoices[idx];
          if (inv) {
            state.modalInvoiceIdx = idx;
            const paid = inv.pays.reduce((a, b) => a + b, 0);
            const rem = Math.max(0, inv.total - paid);
            $('modalTitle').textContent = `تفاصيل الفاتورة (${inv.invNo}) - ${inv.customer}`;

            if (inv.type === 'sink' && inv.rawPayload) {
              $('modalDiagramWrap').innerHTML = buildSinkDiagramSVG(
                inv.rawPayload.shape || 'L',
                inv.rawPayload.len1 || 0,
                inv.rawPayload.len2 || 0
              );
              $('modalDiagramWrap').classList.remove('hidden');
            } else {
              $('modalDiagramWrap').classList.add('hidden');
            }

            $('modalBodyText').textContent =
              inv.summaryText +
              `\n\n📌 حالة السداد الحالية:\n• الكلي: $${inv.total.toFixed(2)}\n• إجمالي المدفوع (${inv.pays.length} دفعات): $${paid.toFixed(2)}\n• المتبقي: $${rem.toFixed(2)}`;
            $('modalOverlay').classList.remove('hidden');
          }
          return;
        }

        const delBtn = e.target.closest('[data-led-del]');
        if (delBtn) {
          const idx = parseInt(delBtn.getAttribute('data-led-del'), 10);
          if (!isNaN(idx) && state.invoices[idx]) {
            state.invoices.splice(idx, 1);
            renderCustomerLedger();
            saveToStorage(true);
            showNotice('تم حذف الفاتورة من السجل.');
          }
        }
      });

      $('btnCloseModal').addEventListener('click', () => {
        $('modalOverlay').classList.add('hidden');
      });

      $('btnModalCopy').addEventListener('click', () => {
        copyTextToClipboard($('modalBodyText').textContent, 'تم نسخ تفاصيل الفاتورة بنجاح.');
      });

      $('btnModalLoad').addEventListener('click', () => {
        const inv = state.invoices[state.modalInvoiceIdx];
        $('modalOverlay').classList.add('hidden');
        if (!inv || !inv.rawPayload) return;

        if (inv.type === 'stone') {
          const p = inv.rawPayload;
          state.stoneRows = Array.isArray(p.stoneRows) ? p.stoneRows.map((x) => ({ ...x })) : [];
          $('stCustName').value = p.stCustName || '';
          $('stCustPhone').value = p.stCustPhone || '';
          $('stInvDate').value = p.stInvDate || todayISO();
          $('stInvNo').value = p.stInvNo || 'ST-1001';
          $('stPaidFirst').value = String(inv.pays.reduce((a, b) => a + b, 0));
          renderStoneInvoice(false);
          showTab(0);
          showNotice('تم تحميل فاتورة الحجر في الحاسبة، يمكنك طباعتها على ورقة واحدة الآن.');
        } else {
          const p = inv.rawPayload;
          state.extras = Array.isArray(p.extras) ? p.extras.map((x) => ({ ...x })) : [];
          state.manualStands = Boolean(p.manualStands);
          $('len1').value = p.len1 || '320';
          $('len2').value = p.len2 || '250';
          if (state.granites[parseInt(p.selGranite, 10)]) $('selGranite').value = p.selGranite;
          if (state.works[parseInt(p.selWork, 10)]) $('selWork').value = p.selWork;
          $('selSkirt').value = p.selSkirt || '10';
          $('selWall').value = p.selWall || '0';
          $('inpStands').value = p.inpStands || '0';
          $('inpLegs').value = p.inpLegs || '0';
          $('chkBase').checked = Boolean(p.chkBase);
          $('chkCut').checked = Boolean(p.chkCut);
          $('chkSink').checked = Boolean(p.chkSink);
          $('inpSinkPrice').value = p.inpSinkPrice || '0';
          $('invCustomer').value = p.invCustomer || '';
          $('invCustPhone').value = p.invCustPhone || '';
          $('invDate').value = p.invDate || todayISO();
          $('invNumber').value = p.invNumber || 'GR-1001';
          $('invPaidFirst').value = String(inv.pays.reduce((a, b) => a + b, 0));
          renderExtras();
          setShape(p.shape === 'I' ? 'I' : 'L', true, false);
          showTab(1);
          showNotice('تم تحميل فاتورة المجلى في الحاسبة، يمكنك طباعتها على ورقة واحدة الآن.');
        }
      });

      // البضاعة الداخلة / الموردون
      $('btnAddInc').addEventListener('click', () => {
        const cat = $('incCategory').value;
        const goods = ($('incGoods').value || '').trim();
        const center = ($('incCenter').value || '').trim();
        const total = parseFloat($('incTotal').value);
        const pay1 = parseFloat($('incPay1').value) || 0;

        if (!goods || !center || isNaN(total) || total <= 0) {
          showNotice('يرجى إدخال اسم البضاعة، اسم المركز/المورد، ومبلغ كلي أكبر من صفر.', true);
          return;
        }

        state.incoming.unshift({
          cat,
          g: goods,
          c: center,
          tot: total,
          pays: pay1 > 0 ? [pay1] : [],
        });

        if (pay1 > 0) {
          recordCashTransaction(
            'out',
            'دفعة لمورد بضاعة',
            pay1,
            center,
            `دفعة أولى بضاعة (${cat}: ${goods})`,
            todayISO(),
            true
          );
        }

        $('incGoods').value = '';
        $('incCenter').value = '';
        $('incTotal').value = '';
        $('incPay1').value = '';
        renderIncoming();
        saveToStorage(true);
        showNotice(
          pay1 > 0
            ? 'تم تسجيل قيد البضاعة وخصم الدفعة الأولى من الصندوق.'
            : 'تم تسجيل قيد البضاعة الداخلة بنجاح.'
        );
      });

      $('incList').addEventListener('click', (e) => {
        const payBtn = e.target.closest('[data-pay]');
        if (payBtn) {
          const idx = parseInt(payBtn.getAttribute('data-pay'), 10);
          const inp = $('payInp_' + idx);
          const val = inp ? parseFloat(inp.value) : NaN;
          if (isNaN(val) || val <= 0) {
            showNotice('يرجى إدخال قيمة دفعة صحيحة أكبر من صفر.', true);
            return;
          }
          const item = state.incoming[idx];
          if (item) {
            item.pays.push(val);
            recordCashTransaction(
              'out',
              'دفعة لمورد بضاعة',
              val,
              item.c,
              `دفعة على حساب (${item.g})`,
              todayISO(),
              true
            );
            renderIncoming();
            saveToStorage(true);
            showNotice('تمت إضافة الدفعة للمورد وخصمها من الصندوق.');
          }
          return;
        }

        const delBtn = e.target.closest('[data-dinc]');
        if (delBtn) {
          const idx = parseInt(delBtn.getAttribute('data-dinc'), 10);
          if (!isNaN(idx) && state.incoming[idx]) {
            state.incoming.splice(idx, 1);
            renderIncoming();
            saveToStorage(true);
          }
        }
      });

      // إعدادات الربط مع جيميل والأسعار والنسخ الاحتياطي
      $('btnSaveCloudCfg').addEventListener('click', () => {
        state.cloud.url = ($('gsWebAppUrl').value || '').trim();
        state.cloud.token = ($('gsSecretToken').value || '').trim();
        state.cloud.autoSync = $('gsAutoSync').checked;
        saveCloudConfig();
        showNotice('تم حفظ إعدادات الربط مع حساب جيميل بأمان.');
      });

      $('gsAutoSync').addEventListener('change', () => {
        state.cloud.url = ($('gsWebAppUrl').value || '').trim();
        state.cloud.token = ($('gsSecretToken').value || '').trim();
        state.cloud.autoSync = $('gsAutoSync').checked;
        saveCloudConfig();
      });

      $('btnPushCloud').addEventListener('click', () => {
        state.cloud.url = ($('gsWebAppUrl').value || '').trim();
        state.cloud.token = ($('gsSecretToken').value || '').trim();
        saveCloudConfig();
        pushSnapshotToGmail(false);
      });

      $('btnPullCloud').addEventListener('click', () => {
        state.cloud.url = ($('gsWebAppUrl').value || '').trim();
        state.cloud.token = ($('gsSecretToken').value || '').trim();
        saveCloudConfig();
        pullSnapshotFromGmail();
      });

      $('btnAddS').addEventListener('click', () => {
        const name = ($('newSName').value || '').trim();
        const unit = $('newSUnit').value === 'lm' ? 'lm' : 'sqm';
        const price = parseFloat($('newSPrice').value);
        if (!name || isNaN(price) || price <= 0) {
          showNotice('يرجى إدخال اسم صنف الحجر وسعر أكبر من صفر.', true);
          return;
        }
        state.stones.push({ n: name, u: unit, p: price });
        $('newSName').value = '';
        $('newSPrice').value = '';
        refreshAllSelects();
        saveToStorage(true);
        showNotice('تمت إضافة صنف الحجر.');
      });

      $('btnAddG').addEventListener('click', () => {
        const name = ($('newGName').value || '').trim();
        const price = parseFloat($('newGPrice').value);
        if (!name || isNaN(price) || price <= 0) {
          showNotice('يرجى إدخال اسم الغرانيت وسعر أكبر من صفر.', true);
          return;
        }
        state.granites.push({ n: name, p: price });
        $('newGName').value = '';
        $('newGPrice').value = '';
        refreshAllSelects();
        calcSink(true);
        showNotice('تمت إضافة نوع الغرانيت.');
      });

      $('btnAddW').addEventListener('click', () => {
        const name = ($('newWName').value || '').trim();
        const price = parseFloat($('newWPrice').value);
        if (!name || isNaN(price) || price <= 0) {
          showNotice('يرجى إدخال نوع المصانعة وسعر أكبر من صفر.', true);
          return;
        }
        state.works.push({ n: name, p: price });
        $('newWName').value = '';
        $('newWPrice').value = '';
        refreshAllSelects();
        calcSink(true);
        showNotice('تمت إضافة نوع المصانعة.');
      });

      $('sList').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-ds]');
        if (!btn) return;
        const idx = parseInt(btn.getAttribute('data-ds'), 10);
        if (!isNaN(idx) && state.stones.length > 1) {
          state.stones.splice(idx, 1);
          refreshAllSelects();
          saveToStorage(true);
        }
      });

      $('gList').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-dg]');
        if (!btn) return;
        const idx = parseInt(btn.getAttribute('data-dg'), 10);
        if (!isNaN(idx) && state.granites.length > 1) {
          state.granites.splice(idx, 1);
          refreshAllSelects();
          calcSink(true);
        }
      });

      $('wList').addEventListener('click', (e) => {
        const btn = e.target.closest('[data-dw]');
        if (!btn) return;
        const idx = parseInt(btn.getAttribute('data-dw'), 10);
        if (!isNaN(idx) && state.works.length > 1) {
          state.works.splice(idx, 1);
          refreshAllSelects();
          calcSink(true);
        }
      });

      $('btnExportJson').addEventListener('click', () => {
        try {
          const dataStr = JSON.stringify(getSnapshot(), null, 2);
          const blob = new Blob([dataStr], { type: 'application/json;charset=utf-8' });
          const url = URL.createObjectURL(blob);
          const link = document.createElement('a');
          link.href = url;
          link.download = `maskana-sawmill-backup-${todayISO()}.json`;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          setTimeout(() => URL.revokeObjectURL(url), 1000);
          showNotice('تم تصدير النسخة الاحتياطية JSON بنجاح.');
        } catch (err) {
          showNotice('تعذر تصدير ملف JSON.', true);
        }
      });

      $('btnImportJson').addEventListener('click', () => $('fileImportJson').click());

      $('fileImportJson').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function (ev) {
          try {
            const parsed = JSON.parse(String(ev.target.result || ''));
            if (!parsed || typeof parsed !== 'object') {
              showNotice('ملف JSON غير صالح.', true);
              return;
            }
            applySnapshot(parsed);
            saveToStorage(true);
            showNotice('تم استيراد النسخة الاحتياطية وحفظها بنجاح.');
          } catch (err) {
            showNotice('تعذر قراءة ملف JSON، تأكد من سلامته.', true);
          }
        };
        reader.readAsText(file, 'utf-8');
        e.target.value = '';
      });

      $('btnResetDefaults').addEventListener('click', () => {
        state.granites = DEFAULT_GRANITES.map((x) => ({ ...x }));
        state.works = DEFAULT_WORKS.map((x) => ({ ...x }));
        state.stones = DEFAULT_STONES.map((x) => ({ ...x }));
        refreshAllSelects();
        calcSink(true);
        showNotice('تمت إعادة ضبط جميع الأسعار الافتراضية للحجر والغرانيت والمصانعة.');
      });

      // التهيئة الابتدائية
      $('stInvDate').value = todayISO();
      $('invDate').value = todayISO();
      $('cashDate').value = todayISO();
      populateCashCategories();
      loadCloudConfig();

      const loaded = loadFromStorage();
      if (!loaded) {
        refreshAllSelects();
        updateStoneLinePreview();
        renderStoneInvoice(false);
        renderExtras();
        calcSink(false);
        renderCashBox();
        renderCustomerLedger();
        renderIncoming();
        saveToStorage(false);
      } else {
        updateStoneLinePreview();
      }
    })();
  </script>
</body>
</html>
