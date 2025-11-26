<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <title>ABDO MOSA</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Tahoma, Arial, sans-serif;
      background: #000;
      color: #fff;
      margin: 0;
      direction: rtl;
    }
    header {
      background: #111;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 32px;
      color: #1e90ff;
      letter-spacing: 2px;
    }
    nav a {
      color: #fff;
      margin: 0 12px;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #1e90ff;
    }
    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
      text-align: center;
    }
    h2 {
      color: #1e90ff;
      margin-bottom: 20px;
    }
    .services-container, .projects-container {
      display: flex;
      justify-content: center;
      gap: 30px;
      flex-wrap: wrap;
    }
    .service, .project {
      background: #111;
      border: 2px solid #1e90ff;
      padding: 20px;
      border-radius: 8px;
      width: 250px;
    }
    .service h3, .project h3 {
      color: #1e90ff;
      margin-bottom: 10px;
    }
    .project img {
      max-width: 100%;
      border-radius: 6px;
      margin-bottom: 10px;
    }
    #contact ul {
      list-style: none;
      padding: 0;
    }
    #contact li {
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 12px;
      font-size: 18px;
      gap: 8px;
    }
    #contact a {
      color: #1e90ff;
      text-decoration: none;
    }
    #contact a:hover {
      text-decoration: underline;
    }
    footer {
      background: #111;
      color: #fff;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
    footer p {
      margin: 0;
      font-size: 14px;
      color: #aaa;
    }
    .social a {
      margin: 0 8px;
      display: inline-block;
    }
    .social svg {
      transition: transform 0.3s;
    }
    .social svg:hover {
      transform: scale(1.2);
      filter: drop-shadow(0 0 5px #1e90ff);
    }
  </style>
</head>
<body>

  <header>
    <h1>ABDO MOSA</h1>
    <nav>
      <a href="#about">نبذة</a>
      <a href="#contact">تواصل</a>
      <a href="#services">الخدمات</a>
      <a href="#projects">مشاريعي</a>
    </nav>
  </header>

  <section id="about">
    <h2>نبذة عني</h2>
    <p>أنا مطوّر مواقع متخصص في تصميم واجهات حديثة وسريعة.</p>
    <p>بشتغل على بناء مواقع بسيطة لكن قوية، واهتم بالسرعة وتجربة المستخدم.</p>
  </section>

  <section id="contact">
    <h2>تواصل معي</h2>
    <ul>
      <li>
        <!-- Email -->
        📧 <a href="mailto:abdo572009ahmed@gmail.com">abdo572009ahmed@gmail.com</a>
      </li>
      <li>
        <!-- WhatsApp -->
        📱 <a href="https://wa.me/201062707461" target="_blank">01062707461</a>
      </li>
      <li>
        <!-- LinkedIn -->
        🔗 <a href="https://linkedin.com/in/abdo" target="_blank">LinkedIn</a>
      </li>
      <li>
        <!-- Facebook -->
        📘 <a href="https://www.facebook.com/profile.php?id=61579011426478" target="_blank">Facebook</a>
      </li>
      <li>
        <!-- Instagram -->
        📷 <a href="https://www.instagram.com/abdomosaaaa/?next=%2F" target="_blank">Instagram</a>
      </li>
    </ul>
  </section>

  <section id="services">
    <h2>الخدمات</h2>
    <div class="services-container">
      <div class="service">
        <h3>تطوير المواقع</h3>
        <p>بناء مواقع حديثة وسريعة ومتجاوبة.</p>
      </div>
      <div class="service">
        <h3>تصميم واجهات المستخدم</h3>
        <p>تصميم واجهات سهلة الاستخدام وتجربة رائعة.</p>
      </div>
      <div class="service">
        <h3>تحسين محركات البحث</h3>
        <p>تحسين ترتيب الموقع وظهوره في محركات البحث.</p>
      </div>
    </div>
  </section>

  <section id="projects">
    <h2>مشاريعي</h2>
    <div class="projects-container">
      <div class="project">
        <h3>موقع شخصي</h3>
        <p>موقع شخصي يعرض المهارات والمشاريع.</p>
      </div>
      <div class="project">
        <h3>متجر إلكتروني</h3>
        <p>متجر إلكتروني مع دمج الدفع.</p>
      </div>
      <div class="project">
        <h3>صفحة هبوط</h3>
        <p>صفحة هبوط مصممة لشركة محلية.</p>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2025 ABDO MOSA — جميع الحقوق محفوظة</p>
    <div class="social">
      📧 <a href="mailto:abdo572009ahmed@gmail.com">Email</a>
      📱 <a href="https://wa.me/201062707461" target="_blank">WhatsApp</a>
      🔗 <a href="https://linkedin.com/in/abdo" target="_blank">LinkedIn</a>
      📘 <a href="https://www.facebook.com/profile.php?id=61579011426478" target="_blank">Facebook</a>
      📷 <a href="https://www.instagram.com/abdomosaaaa/?next=%2F" target="_blank">Instagram</a>
    </div>
  </footer>

</body>
</html>
