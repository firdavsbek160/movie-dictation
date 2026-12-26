# Movie Dictation

Kinolardagi gaplarni eshitib yozish (dictation) orqali ingliz tilini o‘rganish uchun sokin va yengil veb-ilova.

## Tuzilma
- `index.html` — asosiy ilova (HTML, CSS va JS bitta faylda, freymvorksiz)
- `assets/hero.jpg` — bosh sahifa surati
- `videos/catalog.json` — ulangan videolar va vaqtli gaplar ro‘yxati
- `videos/catalog.example.json` — yangi video qo‘shish uchun namuna
- `videos/README.md` — lokal video/subtitr qo‘shish qo‘llanmasi

## Lokal ishga tushirish
YouTube pleyeri ishlashi uchun HTTP server orqali oching:

```bash
python -m http.server 8765 --bind 127.0.0.1
```

So‘ng brauzerda `http://127.0.0.1:8765/` manzilini oching.
