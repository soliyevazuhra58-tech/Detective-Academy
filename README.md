# 007 Detective Academy

O‘zbek tilidagi interaktiv detektiv tergov simulyatori. Dalillarni toping, gumondorlarni so‘roq qiling va dalillarga asoslanib yakuniy xulosa chiqaring.

## Ishga tushirish

Bu loyiha oddiy statik web ilova:
- `index.html` — sahifa tuzilishi
- `style.css` — responsive dizayn
- `app.js` — tergov mexanikasi va brauzerda saqlash

Local ishga tushirish uchun `index.html` faylini brauzerda oching.

## Vercel orqali deploy

1. Vercel hisobingizga kiring.
2. **Add New → Project** ni tanlang.
3. `soliyevazuhra58-tech/Detective-Academy` GitHub repository'sini import qiling.
4. Framework Preset: **Other**.
5. Build Command va Output Directory bo‘sh qolsin.
6. **Deploy** tugmasini bosing.

## GitHub Pages

Repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Eslatma

O‘yin progressi hozircha foydalanuvchining brauzeridagi `localStorage` da saqlanadi. Keyingi versiyada yangi tergov ishlari, ko‘proq darajalar va bulutli profil qo‘shish mumkin.


## Qo‘shimcha interaktiv imkoniyatlar

- Ishlar arxivida qidiruv va holat bo‘yicha filtrlash.
- Gumondorlar va hodisa joyi uchun fotosuratlar (Unsplash).
- Dalillar bo‘yicha bosqichma-bosqich ishoralar.
- Qurilmada avtomatik saqlanadigan tergov kundaligi.
- Klaviatura yorliqlari: `/` — arxiv qidiruvi, `1–5` — tergov bo‘limlari, `Esc` — oynani yopish.
- Lucide ikonkalari va mobil qurilmalarga mos qo‘shimcha dizayn.

### Fayllar

- `enhancements.css` — yangi responsive komponentlar va fotosuratlar dizayni.
- `enhancements.js` — qidiruv, filtr, ishora, kundalik va klaviatura boshqaruvi.
- `assets/academy-mark.svg` — loyiha belgisi.

Fotosuratlar internet orqali Unsplash CDN’dan yuklanadi. Progress va kundalik brauzerning `localStorage` xotirasida saqlanadi.
