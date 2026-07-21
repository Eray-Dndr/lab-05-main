# Student Dashboard

Student Dashboard, React ile geliştirdiğim bir öğrenci yönetim uygulamasıdır. Uygulama üzerinden öğrenci ekleyebilir, öğrencileri silebilir, isim ile arama yapabilir, not durumuna göre filtreleme gerçekleştirebilir ve öğrencileri notlarına göre sıralayabilirsiniz.

## Özellikler

* Öğrenci ekleme
* Öğrenci silme
* İsim ile arama
* Başarılı / başarısız öğrencileri filtreleme
* Notlara göre artan ve azalan sıralama
* Gerçek zamanlı liste güncelleme

## Kullanılan Teknolojiler

* React
* Vite
* JavaScript
* HTML
* CSS

## Proje Yapısı

```text
student-dashboard
│
├── public/
├── src/
│   ├── components/
│   │   ├── StudentControls.jsx
│   │   ├── StudentForm.jsx
│   │   ├── StudentItem.jsx
│   │   └── StudentList.jsx
│   ├── styles/
│   ├── App.jsx
│   └── main.jsx
├── package.json
└── vite.config.js
```

## Kurulum

Projeyi klonladıktan sonra aşağıdaki komutları çalıştırabilirsiniz.

```bash
npm install
npm run dev
```

Ardından Vite'ın oluşturduğu yerel adres üzerinden uygulamayı çalıştırabilirsiniz.

## Kullandığım Yapılar

* React Functional Components
* Props
* `useState`
* Listeleme (`map`)
* Koşullu render
* Form yönetimi
* `filter`, `sort` ve `includes` metodları
* Component yapısı ve state yönetimi
