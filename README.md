<h1 align="center">🔐 Prototurk-Auth</h1>

<p align="center">
React, Redux Toolkit ve Firebase Authentication kullanılarak geliştirilmiş bir kimlik doğrulama (authentication) uygulamasıdır.
Kullanıcı kaydı, girişi, profil güncelleme ve e-posta doğrulama gibi temel auth işlemlerini içerir.
</p>

<hr>

<h2>📌 Proje Amacı</h2>

<p>
Bu proje, React ile bileşen tabanlı mimariyi, Redux Toolkit ile merkezi state yönetimini,
Firebase Authentication entegrasyonunu ve korumalı sayfa akışlarını pratikte uygulamak amacıyla geliştirilmiştir.
</p>

<ul>
<li>E-posta ve parola ile kullanıcı kaydı ve girişi</li>
<li>Oturum açma / kapatma (login / logout)</li>
<li>Profil bilgilerini (ad-soyad, fotoğraf) güncelleme</li>
<li>Parola güncelleme</li>
<li>E-posta doğrulama maili gönderme</li>
<li>Redux Toolkit ile merkezi oturum (auth) state yönetimi</li>
<li>Toast bildirimleri ile kullanıcı geri bildirimi</li>
</ul>

<hr>

<h2>🛠️ Kullanılan Teknolojiler</h2>

<ul>
<li>React</li>
<li>Redux Toolkit</li>
<li>React Redux</li>
<li>React Router DOM</li>
<li>Firebase Authentication</li>
<li>TailwindCSS v4</li>
<li>React Hot Toast</li>
<li>Vite</li>
<li>JavaScript (ES6+)</li>
</ul>

<hr>

<h2>✨ Öne Çıkan Özellikler</h2>

<ul>
<li>Firebase ile gerçek kimlik doğrulama (e-posta / parola)</li>
<li>onAuthStateChanged ile global oturum dinleyicisi</li>
<li>Giriş durumuna göre koşullu sayfa render'ı</li>
<li>Profil ve parola güncelleme formları</li>
<li>E-posta doğrulama akışı</li>
<li>Redux Toolkit ile serileştirilebilir (serializable) state yönetimi</li>
<li>React Hot Toast ile başarı ve hata bildirimleri</li>
<li>Ortam değişkenleri (.env) ile güvenli Firebase yapılandırması</li>
<li>Responsive ve modern kullanıcı arayüzü</li>
</ul>

<hr>

<h2>📂 Proje Yapısı</h2>

<pre>
prototurk-auth/
│
├── public/
│
├── src/
│   ├── components/
│   │   └── UpdateProfile.jsx
│   │
│   ├── firebase/
│   │   └── index.js
│   │
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   └── Register.jsx
│   │
│   ├── store/
│   │   ├── auth.js
│   │   └── index.js
│   │
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── .env
├── .env.example
├── .gitignore
├── eslint.config.js
├── image.gif
├── image.png
├── index.html
├── package-lock.json
├── package.json
├── README.md
└── vite.config.js
</pre>

<hr>

<h2>📸 Proje Önizleme</h2>

<p align="center">
<img src="image.png" width="90%">
</p>

<hr>

<h2>🎥 Demo (GIF)</h2>

<p align="center">
<img src="image.gif" width="90%">
</p>

<hr>

<h2>🚀 Kurulum</h2>

<p>Projeyi klonlayın:</p>

<pre>
git clone https://github.com/kenansonmez1617-hub/prototurk-auth.git
</pre>

<p>Proje klasörüne girin:</p>

<pre>
cd prototurk-auth
</pre>

<p>Bağımlılıkları yükleyin:</p>

<pre>
npm install
</pre>

<p>.env.example dosyasını .env olarak kopyalayın ve Firebase bilgilerinizi girin:</p>

<pre>
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id
</pre>

<p>Projeyi çalıştırın:</p>

<pre>
npm run dev
</pre>

<hr>

<h2>🔮 Geliştirilebilir Özellikler</h2>

<ul>
<li>Google ile giriş (GoogleAuthProvider)</li>
<li>Parola sıfırlama (şifremi unuttum) akışı</li>
<li>Korumalı route (private route) yapısı</li>
<li>E-posta güncelleme (verifyBeforeUpdateEmail)</li>
<li>Profil fotoğrafı yükleme (Firebase Storage)</li>
<li>Unit testler ile test coverage</li>
</ul>

<hr>

<h2>🌐 GitHub Repository</h2>

<p>
Repository Linki:<br>
<a href="https://github.com/kenansonmez1617-hub/prototurk-auth" target="_blank">
https://github.com/kenansonmez1617-hub/prototurk-auth
</a>
</p>

<hr>

<h2>👨‍💻 Geliştirici</h2>

<p>
<strong>Kenan Sönmez</strong><br>
Frontend Developer
</p>

<p>
GitHub:<br>
<a href="https://github.com/kenansonmez1617-hub" target="_blank">
https://github.com/kenansonmez1617-hub
</a>
</p>

<p>
LinkedIn:<br>
<a href="https://www.linkedin.com/in/kenan-sonmez" target="_blank">
https://www.linkedin.com/in/kenan-sonmez
</a>
</p>

<hr>

<h2>📄 Lisans</h2>

<p>
Bu proje eğitim ve portfolyo amaçlı geliştirilmiştir.
İncelenebilir ve geliştirilebilir.
</p>

<hr>

<p align="center">
⭐ Projeyi beğendiyseniz GitHub üzerinden yıldız bırakabilirsiniz.
</p>
