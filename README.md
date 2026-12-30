# Üniversite Tanıtım Günleri Bölüm Analizi (Soru 19.44)

Bu proje, C programlama dersi dönem projesi kapsamında geliştirilmiştir. Uygulama, üniversite tanıtım günlerine gelen aday öğrencilerin kayıtlarının tutulduğu `tanitim.txt` dosyasını okuyarak en fazla bilgi alınan mühendislik bölümünü tespit eder ve sonucu `bilgi.txt` dosyasına kaydeder.

## 👥 Proje Ekibi
- **Şube / Grup No:** `[Şube No]` - Grup `[Grup No]`
- **Grup Üyeleri:**
  1. `[1. Öğrenci Adı Soyadı]` - `[Öğrenci No]` (Proje Raporu, Test ve Dokümantasyon)
  2. `[2. Öğrenci Adı Soyadı]` - `[Öğrenci No]` (Algoritma, Akış Diyagramı ve GitHub Yönetimi)
  3. `[3. Öğrenci Adı Soyadı]` - `[Öğrenci No]` (C Kodlama, Struct & Pointer Mimarisi)

## 📌 Problem Tanımı
Başkent Üniversitesi tanıtım günlerine gelen aday öğrencilerin ad, soyad ve bilgi almak istedikleri 5 mühendislik bölümünün kısaltmaları (`BIL`, `END`, `MAK`, `EEM`, `BME`) `tanitim.txt` dosyasında tutulmaktadır. Bir aday öğrenci birden fazla bölüm hakkında bilgi alabilmektedir. Program, tüm kayıtları tarayarak ziyarete gelen adaylara **en fazla tanıtımı yapılan bölümü** ve **kaç kişiye tanıtıldığını** `bilgi.txt` dosyasına yazar.

## 🛠️ Teknik Özellikler
Proje değerlendirme kriterlerine uygun olarak aşağıdaki C yapıları kullanılmıştır:
- **Struct & Dizi (`struct Bolum`):** Bölüm kısaltmaları ve öğrenci sayaçları paralel diziler yerine 5 elemanlı bir `struct` dizisi içinde tutulmuştur.
- **Pointer Kullanımı:** Alt fonksiyonlarda dizi elemanlarına pointer aritmetiği `(bolumDizisi + i)->kisiSayisi` ile erişilmiş ve en çok tanıtılan bölümün bellek adresi (`struct Bolum*`) döndürülmüştür.
- **Güvenli Dosya Okuma (`fgets` & `strtok`):** Dosya satır satır okunarak her satırdaki ilk iki kelime (Ad ve Soyad) atlanmış, yalnızca 3. kelimeden itibaren yer alan bölüm kısaltmaları sayılmıştır.
- **Hata Kontrolü:** Giriş ve çıkış dosyalarının açılma durumları `NULL` kontrolü ile doğrulanmıştır.

## 📂 Dosya Yapısı
```text
├── main.c                     # C kaynak kodu
├── tanitim.txt                # Örnek aday öğrenci giriş verileri
├── bilgi.txt                  # Program çalıştığında oluşan sonuç dosyası
├── akis_diyagrami_19_44.png   # Algoritma akış şeması
└── README.md                  # Proje açıklama dosyası
```

## 🚀 Kurulum ve Çalıştırma

Projeyi bilgisayarınızda derleyip çalıştırmak için `gcc` derleyicisini kullanabilirsiniz (C dosyanızın adına göre `main.c` kısmını güncelleyin):

```bash
gcc main.c -o tanitim_analiz
./tanitim_analiz
```
*(Windows CMD veya PowerShell kullanıyorsanız çalıştırmak için `tanitim_analiz.exe` yazabilirsiniz.)*

## 📄 Örnek Giriş ve Çıkış

**Örnek `tanitim.txt` İçeriği:**
```text
Selma Celem END MAK BIL EEM
Turker Veli EEM BIL
Cenk Bayat BME
Ahmet Cingoz EEM BME
Zeynep Kaya BME END
Ali Demir EEM MAK BME
Merve Yilmaz BME
```

**Oluşan `bilgi.txt` ve Konsol Çıktısı:**
```text
En fazla bilgi alinan bolum: BME
5 kisiye tanitilmistir
```
