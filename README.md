# Free-lancer-website-ly
Web page 
ها هو الكود الكامل في ملف HTML واحد مع جميع التحسينات المطلوبة:

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="منصة للعمل الحر تربط بين العملاء والمستقلين المحترفين">
  <title>منصة العمل الحر | FreelanceHub</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com?plugins=forms,line-clamp"></script>
  
  <!-- Google Fonts -->
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap">
  
  <style>
    /* Base Styles */
    body {
      font-family: 'Tajawal', sans-serif;
      line-height: 1.6;
    }
    
    /* Transitions */
    .smooth-transition {
      transition: all 0.3s ease;
    }
    
    /* Utility Classes */
    .text-ellipsis {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    
    /* Form Inputs */
    .form-input {
      width: 100%;
      padding: 0.5rem;
      border: 1px solid #e5e7eb;
      border-radius: 0.375rem;
      background-color: #fff;
    }
    
    .form-input:focus {
      outline: none;
      ring-width: 2px;
      ring-color: #3b82f6;
      border-color: #3b82f6;
    }
    
    .dark .form-input {
      border-color: #374151;
      background-color: #374151;
      color: #f3f4f6;
    }
    
    /* Buttons */
    .btn-primary {
      background-color: #2563eb;
      color: #fff;
      padding: 0.5rem 1.5rem;
      border-radius: 0.375rem;
    }
    
    .btn-primary:hover {
      background-color: #1d4ed8;
    }
    
    .btn-secondary {
      background-color: #e5e7eb;
      color: #1f2937;
      padding: 0.5rem 1.5rem;
      border-radius: 0.375rem;
    }
    
    .dark .btn-secondary {
      background-color: #374151;
      color: #f3f4f6;
    }
    
    .dark .btn-secondary:hover {
      background-color: #4b5563;
    }
    
    /* Cards */
    .card {
      padding: 1rem;
      border: 1px solid #e5e7eb;
      border-radius: 0.5rem;
      box-shadow: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
    }
    
    .card:hover {
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
    }
    
    .dark .card {
      border-color: #374151;
      background-color: #1f2937;
    }
    
    /* Dark Mode */
    @media (prefers-color-scheme: dark) {
      .dark\:bg-gray-900 {
        background-color: #111827;
      }
      .dark\:text-gray-100 {
        color: #f3f4f6;
      }
      .dark\:bg-gray-800 {
        background-color: #1f2937;
      }
      .dark\:border-gray-700 {
        border-color: #374151;
      }
    }
    
    /* Responsive */
    @media (max-width: 768px) {
      .nav-menu {
        flex-direction: column;
        align-items: flex-start;
      }
      
      .search-container {
        width: 100%;
      }
    }
  </style>
</head>
<body class="bg-gray-100 text-gray-800 dark:bg-gray-900 dark:text-gray-100">

  <!-- شريط التنقل -->
  <nav class="bg-white dark:bg-gray-800 shadow-md p-4 flex flex-col md:flex-row justify-between items-center sticky top-0 z-50">
    <div class="text-2xl font-bold text-blue-600 dark:text-blue-400 mb-4 md:mb-0">FreelanceHub</div>
    <div class="flex flex-wrap justify-center gap-4">
      <a href="#dashboard" class="text-gray-700 dark:text-gray-300 hover:text-blue-600 dark:hover:text-blue-400 smooth-transition px-3 py-1 rounded">لوحة التحكم</a>
      <a href="#postjob" class="text-gray-700 dark:text-gray-300 hover:text-blue-600 dark:hover:text-blue-400 smooth-transition px-3 py-1 rounded">نشر وظيفة</a>
      <a href="#findjob" class="text-gray-700 dark:text-gray-300 hover:text-blue-600 dark:hover:text-blue-400 smooth-transition px-3 py-1 rounded">البحث عن وظائف</a>
      <a href="#rating" class="text-gray-700 dark:text-gray-300 hover:text-blue-600 dark:hover:text-blue-400 smooth-transition px-3 py-1 rounded">التقييمات</a>
      <div class="flex gap-2">
        <a href="#login" class="bg-blue-50 dark:bg-gray-700 text-blue-600 dark:text-blue-400 px-4 py-1 rounded hover:bg-blue-100 dark:hover:bg-gray-600 smooth-transition">تسجيل الدخول</a>
        <a href="#signup" class="bg-blue-600 text-white px-4 py-1 rounded hover:bg-blue-700 smooth-transition">تسجيل جديد</a>
      </div>
    </div>
  </nav>

  <!-- المحتوى الرئيسي -->
  <main class="container mx-auto px-4 py-8 max-w-7xl">
    <!-- قسم لوحة التحكم -->
    <section id="dashboard" class="mb-12 p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md">
      <h2 class="text-2xl font-semibold mb-6 text-center md:text-right">لوحة التحكم - مشاريعي</h2>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        <div class="card smooth-transition">
          <h3 class="font-bold text-lg">تصميم تطبيق جوال</h3>
          <p class="text-gray-600 dark:text-gray-400">3 مستقلين | ميزانية $500</p>
          <div class="flex justify-between items-center mt-2">
            <span class="text-xs text-green-600 dark:text-green-400 font-semibold px-2 py-1 bg-green-50 dark:bg-gray-700 rounded">قيد التنفيذ</span>
            <button class="text-blue-600 dark:text-blue-400 text-sm hover:underline">عرض التفاصيل</button>
          </div>
        </div>
        <div class="card smooth-transition">
          <h3 class="font-bold text-lg">برمجة موقع إلكتروني</h3>
          <p class="text-gray-600 dark:text-gray-400">2 مستقلين | ميزانية $800</p>
          <div class="flex justify-between items-center mt-2">
            <span class="text-xs text-yellow-600 dark:text-yellow-400 font-semibold px-2 py-1 bg-yellow-50 dark:bg-gray-700 rounded">قيد الانتظار</span>
            <button class="text-blue-600 dark:text-blue-400 text-sm hover:underline">عرض التفاصيل</button>
          </div>
        </div>
        <div class="card smooth-transition">
          <h3 class="font-bold text-lg">كتابة محتوى تسويقي</h3>
          <p class="text-gray-600 dark:text-gray-400">1 مستقل | ميزانية $300</p>
          <div class="flex justify-between items-center mt-2">
            <span class="text-xs text-blue-600 dark:text-blue-400 font-semibold px-2 py-1 bg-blue-50 dark:bg-gray-700 rounded">جديد</span>
            <button class="text-blue-600 dark:text-blue-400 text-sm hover:underline">عرض التفاصيل</button>
          </div>
        </div>
      </div>
    </section>

    <!-- قسم نشر وظيفة -->
    <section id="postjob" class="mb-12 p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md max-w-3xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6 text-center md:text-right">نشر وظيفة جديدة</h2>
      <form class="space-y-4" id="jobForm">
        <div>
          <label class="block mb-1 font-medium" for="jobTitle">عنوان الوظيفة</label>
          <input id="jobTitle" type="text" placeholder="مثال: مبرمج تطبيقات جوال" class="form-input" required>
        </div>
        <div>
          <label class="block mb-1 font-medium" for="jobDesc">وصف الوظيفة</label>
          <textarea id="jobDesc" placeholder="صف المهام والمتطلبات..." class="form-input h-32" required></textarea>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block mb-1 font-medium" for="budget">الميزانية (دولار)</label>
            <input id="budget" type="number" placeholder="مثال: 500" class="form-input" required>
          </div>
          <div>
            <label class="block mb-1 font-medium" for="duration">المدة</label>
            <select id="duration" class="form-input" required>
              <option value="" disabled selected>اختر المدة</option>
              <option value="1-week">أسبوع واحد</option>
              <option value="2-weeks">أسبوعين</option>
              <option value="1-month">شهر واحد</option>
              <option value="flexible">مرن</option>
            </select>
          </div>
        </div>
        <div>
          <label class="block mb-1 font-medium" for="skills">المهارات المطلوبة</label>
          <input id="skills" type="text" placeholder="مثال: React, UI/UX, MySQL" class="form-input" required>
          <p class="text-sm text-gray-500 dark:text-gray-400 mt-1">افصل بين المهارات بفواصل</p>
        </div>
        <div class="flex justify-end">
          <button type="submit" class="btn-primary">
            نشر الوظيفة
          </button>
        </div>
      </form>
    </section>

    <!-- قسم البحث عن وظائف -->
    <section id="findjob" class="mb-12 p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md">
      <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-6 gap-4">
        <h2 class="text-2xl font-semibold">الوظائف المتاحة</h2>
        <div class="w-full md:w-auto flex gap-2">
          <input type="text" placeholder="ابحث عن وظائف..." class="form-input flex-grow">
          <button class="btn-primary px-4 py-2">بحث</button>
        </div>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <div class="card smooth-transition">
          <div class="flex justify-between items-start mb-2">
            <h3 class="font-bold text-lg">ترجمة دليل تقني</h3>
            <span class="bg-green-100 dark:bg-gray-700 text-green-800 dark:text-green-400 text-xs px-2 py-1 rounded">جديد</span>
          </div>
          <p class="text-gray-600 dark:text-gray-400 mb-2">ميزانية: $150 | المهارات: الإنجليزية، الهندسة</p>
          <p class="text-sm text-gray-500 dark:text-gray-400 line-clamp-2">مطلوب ترجمة دليل تقني من الإنجليزية إلى العربية مع الحفاظ على المصطلحات الفنية.</p>
          <div class="flex justify-between items-center mt-4">
            <span class="text-sm text-gray-500 dark:text-gray-400">منذ يومين</span>
            <button class="bg-green-600 text-white px-4 py-1 rounded hover:bg-green-700 smooth-transition">تقديم عرض</button>
          </div>
        </div>
        <div class="card smooth-transition">
          <div class="flex justify-between items-start mb-2">
            <h3 class="font-bold text-lg">تدريس رياضيات أونلاين</h3>
            <span class="bg-blue-100 dark:bg-gray-700 text-blue-800 dark:text-blue-400 text-xs px-2 py-1 rounded">شائع</span>
          </div>
          <p class="text-gray-600 dark:text-gray-400 mb-2">ميزانية: $200 | المهارات: الرياضيات، التدريس</p>
          <p class="text-sm text-gray-500 dark:text-gray-400 line-clamp-2">مطلوب مدرس رياضيات لتدريس طالب جامعي عبر الإنترنت لمدة 10 ساعات أسبوعياً.</p>
          <div class="flex justify-between items-center mt-4">
            <span class="text-sm text-gray-500 dark:text-gray-400">منذ أسبوع</span>
            <button class="bg-green-600 text-white px-4 py-1 rounded hover:bg-green-700 smooth-transition">تقديم عرض</button>
          </div>
        </div>
        <div class="card smooth-transition">
          <div class="flex justify-between items-start mb-2">
            <h3 class="font-bold text-lg">تصميم شعار شركة</h3>
            <span class="bg-purple-100 dark:bg-gray-700 text-purple-800 dark:text-purple-400 text-xs px-2 py-1 rounded">مميز</span>
          </div>
          <p class="text-gray-600 dark:text-gray-400 mb-2">ميزانية: $300 | المهارات: التصميم الجرافيكي</p>
          <p class="text-sm text-gray-500 dark:text-gray-400 line-clamp-2">مطلوب مصمم محترف لإنشاء شعار لشركة ناشئة في مجال التكنولوجيا.</p>
          <div class="flex justify-between items-center mt-4">
            <span class="text-sm text-gray-500 dark:text-gray-400">منذ 3 أيام</span>
            <button class="bg-green-600 text-white px-4 py-1 rounded hover:bg-green-700 smooth-transition">تقديم عرض</button>
          </div>
        </div>
      </div>
      <div class="flex justify-center mt-8">
        <button class="btn-secondary">
          عرض المزيد من الوظائف
        </button>
      </div>
    </section>

    <!-- قسم التقييمات -->
    <section id="rating" class="mb-12 p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md max-w-3xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6 text-center md:text-right">تقييم المستقلين / العملاء</h2>
      <form class="space-y-4" id="ratingForm">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block mb-1 font-medium" for="raterName">اسمك</label>
            <input id="raterName" type="text" placeholder="ادخل اسمك" class="form-input" required>
          </div>
          <div>
            <label class="block mb-1 font-medium" for="ratedPerson">اسم الشخص/الشركة</label>
            <input id="ratedPerson" type="text" placeholder="اسم المستقل أو العميل" class="form-input" required>
          </div>
        </div>
        <div>
          <label class="block mb-1 font-medium">التقييم</label>
          <div class="flex justify-center md:justify-start gap-1 text-2xl" id="starRating">
            <span class="text-gray-300 dark:text-gray-600 cursor-pointer hover:text-yellow-400 smooth-transition" data-rating="1">☆</span>
            <span class="text-gray-300 dark:text-gray-600 cursor-pointer hover:text-yellow-400 smooth-transition" data-rating="2">☆</span>
            <span class="text-gray-300 dark:text-gray-600 cursor-pointer hover:text-yellow-400 smooth-transition" data-rating="3">☆</span>
            <span class="text-gray-300 dark:text-gray-600 cursor-pointer hover:text-yellow-400 smooth-transition" data-rating="4">☆</span>
            <span class="text-gray-300 dark:text-gray-600 cursor-pointer hover:text-yellow-400 smooth-transition" data-rating="5">☆</span>
            <input type="hidden" id="ratingValue" required>
          </div>
        </div>
        <div>
          <label class="block mb-1 font-medium" for="feedback">التعليق</label>
          <textarea id="feedback" placeholder="اكتب تعليقك هنا..." class="form-input h-24" required></textarea>
        </div>
        <div class="flex justify-end">
          <button type="submit" class="btn-primary">
            إرسال التقييم
          </button>
        </div>
      </form>
    </section>

    <!-- قسم تسجيل الدخول -->
    <section id="login" class="mb-12 p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md max-w-xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6 text-center md:text-right">تسجيل الدخول</h2>
      <form class="space-y-4" id="loginForm">
        <div>
          <label class="block mb-1 font-medium" for="loginEmail">البريد الإلكتروني</label>
          <input id="loginEmail" type="email" placeholder="you@example.com" class="form-input" required>
        </div>
        <div>
          <label class="block mb-1 font-medium" for="loginPassword">كلمة المرور</label>
          <input id="loginPassword" type="password" placeholder="كلمة المرور" class="form-input" required>
          <div class="flex justify-between items-center mt-1">
            <label class="flex items-center">
              <input type="checkbox" class="rounded border-gray-300 text-blue-600 shadow-sm focus:border-blue-300 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:bg-gray-700">
              <span class="ml-2 text-sm text-gray-600 dark:text-gray-400">تذكرني</span>
            </label>
            <a href="#forgot-password" class="text-sm text-blue-600 dark:text-blue-400 hover:underline">نسيت كلمة المرور؟</a>
          </div>
        </div>
        <div class="flex justify-end">
          <button type="submit" class="btn-primary">
            تسجيل الدخول
          </button>
        </div>
        <div class="text-center md:text-right pt-4 border-t dark:border-gray-700">
          <p class="text-gray-600 dark:text-gray-400">ليس لديك حساب؟ 
            <a href="#signup" class="text-blue-600 dark:text-blue-400 font-medium hover:underline">سجل الآن</a>
          </p>
        </div>
      </form>
    </section>

    <!-- قسم التسجيل -->
    <section id="signup" class="mb-12 p-6 bg-white dark:bg-gray-800 rounded-lg shadow-md max-w-xl mx-auto">
      <h2 class="text-2xl font-semibold mb-6 text-center md:text-right">إنشاء حساب جديد</h2>
      <form class="space-y-4" id="signupForm">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block mb-1 font-medium" for="firstName">الاسم الأول</label>
            <input id="firstName" type="text" placeholder="الاسم الأول" class="form-input" required>
          </div>
          <div>
            <label class="block mb-1 font-medium" for="lastName">الاسم الأخير</label>
            <input id="lastName" type="text" placeholder="الاسم الأخير" class="form-input" required>
          </div>
        </div>
        <div>
          <label class="block mb-1 font-medium" for="signUpEmail">البريد الإلكتروني</label>
          <input id="signUpEmail" type="email" placeholder="you@example.com" class="form-input" required>
        </div>
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <div>
            <label class="block mb-1 font-medium" for="signUpPassword">كلمة المرور</label>
            <input id="signUpPassword" type="password" placeholder="كلمة المرور" class="form-input" required>
          </div>
          <div>
            <label class="block mb-1 font-medium" for="confirmPassword">تأكيد كلمة المرور</label>
            <input id="confirmPassword" type="password" placeholder="أعد إدخال كلمة المرور" class="form-input" required>
          </div>
        </div>
        <div>
          <label class="block mb-1 font-medium" for="userType">أنا</label>
          <select id="userType" class="form-input" required>
            <option value="" disabled selected>اختر نوع الحساب</option>
            <option value="freelancer">مستقل (أبحث عن عمل)</option>
            <option value="company">عميل (أبحث عن مستقلين)</option>
          </select>
        </div>
        <div class="flex items-start">
          <input id="termsAgreement" type="checkbox" class="rounded border-gray-300 text-blue-600 shadow-sm focus:border-blue-300 focus:ring focus:ring-blue-200 focus:ring-opacity-50 dark:bg-gray-700 mt-1" required>
          <label for="termsAgreement" class="ml-2 text-sm text-gray-600 dark:text-gray-400">
            أوافق على <a href="#terms" class="text-blue-600 dark:text-blue-400 hover:underline">الشروط والأحكام</a> و<a href="#privacy" class="text-blue-600 dark:text-blue-400 hover:underline">سياسة الخصوصية</a>
          </label>
        </div>
        <div class="flex justify-end">
          <button type="submit" class="btn-primary">
            إنشاء الحساب
          </button>
        </div>
      </form>
    </section>
  </main>

  <!-- JavaScript -->
  <script>
    // تفعيل نظام التقييم بالنجوم
    document.addEventListener('DOMContentLoaded', function() {
      const stars = document.querySelectorAll('#starRating span');
      const ratingInput = document.getElementById('ratingValue');
      
      stars.forEach(star => {
        star.addEventListener('click', function() {
          const rating = this.getAttribute('data-rating');
          ratingInput.value = rating;
          
          // تحديث مظهر النجوم
          stars.forEach((s, index) => {
            s.textContent = index < rating ? '★' : '☆';
            s.style.color = index < rating ? '#f59e0b' : '';
          });
        });
        
        star.addEventListener('mouseover', function() {
          const hoverRating = this.getAttribute('data-rating');
          stars.forEach((s, index) => {
            s.style.color = index < hoverRating ? '#fbbf24' : '';
          });
        });
        
        star.addEventListener('mouseout', function() {
          const currentRating = ratingInput.value || 0;
          stars.forEach((s, index) => {
            s.style.color = index < currentRating ? '#f59e0b' : '';
          });
        });
      });
      
      // تفعيل الوضع المظلم التلقائي
      if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
        document.documentElement.classList.add('dark');
      }
      
      // تغيير الوضع المظلم عند تغيير إعدادات النظام
      window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', e => {
       