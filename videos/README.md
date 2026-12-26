# Videolarni qo‘shish qo‘llanmasi

Bu papkaga o‘zingiz beradigan inglizcha kino/video qismlarini joylashtirasiz.

## Har bir video uchun tavsiya etilgan format
- Video: `.mp4` (H.264 / AAC — barcha brauzerlarda ishlaydi) yoki `.webm`
- Subtitr (ixtiyoriy, lekin gaplarni aniq bo‘lish uchun qulay): `.srt` yoki `.vtt`

Namuna nomlash:
```text
videos/
├── clip-01.mp4
├── clip-01.srt
└── catalog.json
```

## Videoni saytga qo‘shishning 2 usuli

### 1. Brauzerning o‘zida sinash (darhol)
Saytni ochib, **"Video yuklash"** tugmasi orqali kompyuteringizdagi `.mp4`/`.webm` faylni va `.srt`/`.vtt` subtitrni tanlang (yoki gaplarni qo‘lda kiriting).

### 2. Doimiy katalogga qo‘shish
Videolarni chatda menga yuborsangiz (subtitrsiz bo‘lsa ham), men ularni shu `videos/` papkasiga qo‘yib, `index.html` ichidagi `CATALOG` ro‘yxatiga va `catalog.json` fayliga ulab beraman.

`catalog.json` namunasi uchun [catalog.example.json](./catalog.example.json) fayliga qarang.
