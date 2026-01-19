# Create a simple Arabic aluminum shop website (single-page)
from pathlib import Path

base = Path("/mnt/data/aluminum_website")
base.mkdir(exist_ok=True)

html = """
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>محل الألمنيوم الحديث</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" href="style.css">
</head>
<body>

<header>
  <h1>محل الألمنيوم الحديث</h1>
  <p>نوافذ • أبواب • واجهات • مطابخ ألمنيوم</p>
</header>

<nav>
  <a href="#about">من نحن</a>
  <a href="#services">خدماتنا</a>
  <a href="#gallery">أعمالنا</a>
  <a href="#contact">اتصل بنا</a>
</nav>

<section id="about">
  <h2>من نحن</h2>
  <p>
    نحن محل متخصص في جميع أشغال الألمنيوم والزجاج،
    نقدم جودة عالية، دقة في المواعيد، وأسعار مناسبة.
  </p>
</section>

<section id="services">
  <h2>خدماتنا</h2>
  <ul>
    <li>نوافذ ألمنيوم عازلة</li>
    <li>أبواب ألمنيوم حديثة</li>
    <li>واجهات زجاج وألمنيوم</li>
    <li>مطابخ ألمنيوم</li>
    <li>تصليح وصيانة</li>
  </ul>
</section>

<section id="gallery">
  <h2>بعض أعمالنا</h2>
  <div class="gallery">
    <div class="box">صورة عمل</div>
    <div class="box">صورة عمل</div>
    <div class="box">صورة عمل</div>
  </div>
</section>

<section id="contact">
  <h2>اتصل بنا</h2>
  <p>📞 الهاتف / واتساب: 000000000</p>
  <p>📍 المدينة: ---</p>
</section>

<footer>
  <p>© 2026 محل الألمنيوم الحديث</p>
</footer>

</body>
</html>
"""

css = """
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: #f5f5f5;
  color: #333;
}

header {
  background: #1f2937;
  color: white;
  padding: 30px;
  text-align: center;
}

nav {
  background: #374151;
  padding: 10px;
  text-align: center;
}

nav a {
  color: white;
  margin: 0 10px;
  text-decoration: none;
  font-weight: bold;
}

section {
  padding: 30px;
  background: white;
  margin: 15px;
  border-radius: 8px;
}

h2 {
  color: #1f2937;
}

.gallery {
  display: flex;
  gap: 10px;
}

.box {
  flex: 1;
  background: #d1d5db;
  height: 120px;
  display: flex;
  align-items: center;
  justify-content: center;
}

footer {
  text-align: center;
  padding: 15px;
  background: #1f2937;
  color: white;
}
"""

(base / "index.html").write_text(html, encoding="utf-8")
(base / "style.css").write_text(css, encoding="utf-8")

base
