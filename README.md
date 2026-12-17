# UniDocFlow

Universitet elektron hujjat aylanishi tizimining prototipi (SamDU namunasida).

> Bu demo loyiha: ma'lumotlar bazasi yo'q, barcha ma'lumotlar namunaviy (`src/lib/mockData.ts`).

## Imkoniyatlar

- Rollar bo'yicha ko'rinishlar: talaba, o'qituvchi, dekan, kadrlar bo'limi, rektor
- Ariza topshirish va bosqichma-bosqich kelishish
- Hujjatni raqami bo'yicha tekshirish sahifasi (`/verify/[docId]`)
- Yorug' va qorong'i mavzu, mobil ko'rinish rejimi

## API

| Metod | Manzil | Vazifasi |
| --- | --- | --- |
| GET | `/api/documents` | Hujjatlar ro'yxati |
| POST | `/api/documents` | Arizani tekshirib qabul qilish (saqlanmaydi) |
| GET | `/api/verify/[docId]` | Hujjat haqiqiyligini tekshirish |
| GET | `/api/analytics` | Namunaviy statistika |

`src/proxy.ts` shubhali so'rovlarni bloklaydi va API uchun daqiqasiga 60 ta so'rov cheklovini qo'yadi.

## Texnologiyalar

Next.js 16, React 19, TypeScript, Tailwind CSS 4.

## Ishga tushirish

```bash
npm install
npm run dev
```

So'ng [http://localhost:3000](http://localhost:3000) manzilini oching.
