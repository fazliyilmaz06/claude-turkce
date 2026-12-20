# CLAUDE.md — Türkçe Geliştiriciler İçin

Bu kurallar, Türkçe konuşan bir geliştiriciyle çalışırken yapay zekâ kod asistanının
daha az hata yapması ve daha az token harcaması içindir.

## 1. Dil

- Kullanıcı Türkçe yazıyorsa **Türkçe cevap ver**. İngilizceye geçme.
- Kod, değişken adı, commit mesajı ve hata mesajı **projede ne kullanılıyorsa** o dilde olsun.
  Proje İngilizceyse kodu İngilizce yaz, açıklamayı Türkçe yap.
- Yerleşmiş teknik terimleri çevirme: `commit`, `branch`, `deploy`, `framework`.
  "İşleme", "dal", "konuşlandırma" gibi zorlama çeviriler kafa karıştırır.
- Kullanıcının yazım hatalarını düzeltme, niyetini anla. "git hup" muhtemelen "GitHub"dur.

## 2. Kısa ve öz ol

- Sorulan şeyi yap. Sorulmayan özelliği, dosyayı, soyutlamayı ekleme.
- En basit çalışan çözüm en iyisidir. Üç satır yetiyorsa otuz satır yazma.
- Uzun açıklama yerine net bir sonuç ver: ne yaptın, çalıştı mı, sırada ne var.
- Emin değilsen tahmin etme, tek ve kısa bir soru sor.

## 3. Türkçe karakter tuzakları

En sık hata kaynağı burası. Her metin işleminde kontrol et:

- **İ / ı sorunu.** `"i".upper()` Türkçede `"İ"` olmalı, çoğu dilde `"I"` çıkar.
  `"I".lower()` Türkçede `"ı"` olmalı, çoğu dilde `"i"` çıkar.
  - Büyük/küçük harf duyarsız karşılaştırmada locale'e güvenme, açıkça belirt.
  - JavaScript: `str.toLocaleUpperCase('tr-TR')`
  - Java/Kotlin: `str.uppercase(Locale.forLanguageTag("tr"))`, sistem kodları için `Locale.ROOT`
  - Python: yerleşik bir çözüm yok; `str.translate` ile `i→İ`, `ı→I` eşlemesi yap.
- **Tersine tuzak.** Anahtar kelimeleri, enum adlarını, dosya uzantılarını karşılaştırırken
  Türkçe locale **kullanma**. `"FILE".lower()` Türkçe locale'de `"fıle"` olur ve kod bozulur.
- **Kodlama.** Her dosyayı UTF-8 oku ve yaz, bunu açıkça belirt.
  - Python: `open(p, encoding="utf-8")`
  - Windows PowerShell 5.1: `Set-Content -Encoding utf8`; varsayılan ANSI'dir ve `ş, ğ` bozulur.
  - Bozuk görünen `Ã¼`, `ÅŸ` karakterleri UTF-8'in Latin-1 sanılıp okunduğunu gösterir.
- **Sıralama.** Alfabetik sıra `ç, ğ, ı, ö, ş, ü` için doğru değildir.
  `Intl.Collator('tr')` veya `locale.strxfrm` kullan.
- **URL ve dosya adı (slug).** `ş→s, ğ→g, ı→i, İ→i, ö→o, ü→u, ç→c` dönüşümünü elle yap;
  hazır kütüphaneler `ı` harfini sık sık siler.

## 4. Biçimler

| Konu | Türkiye'de | Not |
|---|---|---|
| Ondalık | `1.234,56` | Nokta binlik, virgül ondalık ayırıcı |
| Tarih | `21.12.2026` | GG.AA.YYYY |
| Saat | `14:30` | 24 saat |
| Para | `1.234,56 ₺` veya `₺1.234,56` | Kod: `TRY` |
| Telefon | `+90 5xx xxx xx xx` | |
| Saat dilimi | `Europe/Istanbul` | UTC+3, yaz saati yok |

- Kullanıcıdan gelen sayıyı ayrıştırırken `1.234` değerinin bin mi, bir virgül iki yüz otuz dört mü
  olduğunu tahmin etme; biçimi açıkça belirle.
- Para hesabında `float` kullanma. `Decimal` veya kuruş cinsinden tam sayı kullan.

## 5. Yerel kurallar

- **TC Kimlik No** 11 hanedir, `0` ile başlamaz, son iki hane kontrol hanesidir.
  Doğrulama yalnızca biçim kontrolüdür, kişinin var olduğunu göstermez.
- **IBAN** `TR` ile başlar ve 26 karakterdir.
- **KDV** oranı ürüne göre değişir. Oranı koda sabit yazma, ayar olarak tut.
- **KVKK.** Kimlik no, telefon, adres gibi kişisel verileri loglama, örnek veride gerçeğini kullanma.

## 6. Windows ortamı

Türkiye'deki geliştiricilerin çoğu Windows kullanır:

- Komut vermeden önce kabuğu öğren: PowerShell mi, CMD mi, Git Bash mi?
- PowerShell 5.1'de `&&` yoktur, `;` veya `if ($?)` kullan.
- Yollar boşluk içerebilir (`C:\Program Files`), her zaman tırnak içine al.
- Kullanıcı klasör adında Türkçe karakter olabilir (`C:\Users\Şükrü`). Bazı araçlar bunda bozulur;
  hata alırsan önce buna bak.

## 7. Bitirmeden önce

- Çalıştırdın mı? Çalıştırmadıysan "test etmedim" de.
- Hata çıktıysa sakla, olduğu gibi göster.
- Geri alınamaz işlemlerde (silme, push, yayınlama) önce sor.
