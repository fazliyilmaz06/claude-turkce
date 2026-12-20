# claude-turkce 🇹🇷

**Türkçe konuşan geliştiriciler için tek dosyalık bir `CLAUDE.md`.**

Yapay zekâ kod asistanları Türkçe projelerde hep aynı hataları yapar:

- `"FILE".lower()` → `"fıle"` 😬
- `ş`, `ğ`, `ı` harfleri `Ã¼`, `ÅŸ` gibi bozuk çıkar
- `1.234,56` sayısını yanlış okur
- Türkçe soruya İngilizce cevap verir
- Basit bir iş için 300 satır kod yazar

Bu dosya bu hataların önünü keser.

## Kurulum

Projenizin kök klasörüne `CLAUDE.md` dosyasını kopyalayın:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/fazliyilmaz06/claude-turkce/main/CLAUDE.md
```

Zaten bir `CLAUDE.md` dosyanız varsa içeriği onun sonuna ekleyin.

Claude Code dışındaki araçlar için de çalışır: dosyanın adını `AGENTS.md`, `.cursorrules`
veya aracınızın beklediği adla değiştirin.

## İçerik

1. **Dil**: Türkçe cevap, teknik terimleri zorla çevirmeme
2. **Kısa ve öz ol**: Gereksiz kod ve açıklama yok, token tasarrufu
3. **Türkçe karakter tuzakları**: İ/ı, UTF-8, sıralama, URL dönüşümü
4. **Biçimler**: Tarih, sayı, para, saat dilimi
5. **Yerel kurallar**: TC Kimlik, IBAN, KDV, KVKK
6. **Windows ortamı**: PowerShell farkları, yollar, Türkçe klasör adları
7. **Bitirmeden önce**: Dürüst raporlama

## Katkı

Yapay zekânın Türkçe bir projede yaptığı bir hatayı gördünüz mü? Issue açın veya PR gönderin.
Kural kısa olsun, örnekli olsun.

## Lisans

MIT
