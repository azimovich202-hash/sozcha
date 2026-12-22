# So‘zcha

Duolingo uslubidagi boshlang‘ich React loyihasi. O‘zbek tilida so‘zlashuvchilar ingliz tilini o‘rganadi.

## MVP imkoniyatlari
- Ochiq bosh sahifa va interaktiv demo
- Yorug‘ va qorong‘i mavzu
- Kirish va ro‘yxatdan o‘tish
- Foydalanuvchi dashboardi: XP, tugagan kurslar, davom ettirish
- Kurslar ro‘yxati va qidiruv
- Har bir kursda test va amaliy topshiriq
- Admin panel: kurs qo‘shish/o‘chirish, savol qo‘shish, foydalanuvchilar

**Demo admin:** `admin@sozcha.uz`, parol istalgan 6 belgi.

> Bu faqat UI. Parol tekshirilmaydi va saqlanmaydi, admin himoyasi haqiqiy emas. Ma’lumotlar localStorage’da. Internetga chiqarishdan oldin backend autentifikatsiyasi kerak.

## Ishga tushirish
Node.js (20 yoki yangiroq) kerak.

```bash
npm install
npm run dev
```
Terminalda chiqqan manzilni oching (odatda http://localhost:5173).

Production uchun: `npm run build` (natija `dist/` papkasida).

## Tuzilishi
```
src/App.jsx      marshrutlar va menyu
src/store.jsx    holat (keyin API bilan almashtiriladi)
src/data.js      boshlang‘ich kurslar
src/Lesson.jsx   test komponenti
src/pages/       Home, Auth, Dashboard, Courses, Admin
```

## Keyingi qadamlar
Backend va ma’lumotlar bazasi, haqiqiy autentifikatsiya va rollar, kursni tahrirlash.
