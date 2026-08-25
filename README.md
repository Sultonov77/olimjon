# Olimjon Yodgorov — Rezyume sayti

Ikki tilli (o'zbek / ingliz), yorug' va qorong'u rejimli shaxsiy rezyume sayti.
Butun sayt bitta `index.html` faylida — o'rnatish, build yoki kutubxonalar talab qilinmaydi.

> **Bilingual (Uzbek / English) personal resume website with light and dark mode.**
> Everything lives in a single `index.html` file — no build step, no dependencies.

## Imkoniyatlar

- 🌐 **Ikki til** — `EN` / `O'Z` tugmasi butun saytni almashtiradi, tanlov brauzerda saqlanadi
- 🌗 **Yorug' / qorong'u rejim** — birinchi kirishda tizim sozlamasiga moslashadi
- 📱 **Barcha qurilmalarga moslashgan** — 320px telefondan 1440px monitorgacha tekshirilgan
- 🎬 **Animatsiyalar** — sahifa ochilish effekti, scroll progress chizig'i, taymlayn chizilishi, raqamlar sanog'i
- 🖨 **PDF** — "PDF yuklab olish" tugmasi chop etish oynasini ochadi, menyu va tugmalar PDF'ga tushmaydi
- ♿ **`prefers-reduced-motion`** yoqilgan foydalanuvchilarda animatsiyalar avtomatik o'chadi

## Ochish

`index.html` faylini brauzerda ikki marta bosing. Tamom.

## Matnni o'zgartirish

`index.html` ni matn muharririda oching va **`const DATA = {`** qatoridan
boshlanadigan bo'limni tahrirlang. Har bir matn ikki tilda yoziladi:

```js
role: { uz:"Bank ishi yo'nalishi talabasi", en:"Banking student" },
```

Chapdagi `uz:` — o'zbekcha, o'ngdagi `en:` — inglizcha varianti.

| Maydon | Nima |
|---|---|
| `name`, `initials` | Ism va avatardagi bosh harflar |
| `photo` | Rasm fayli nomi. Bo'sh qoldirilsa yoki fayl topilmasa — bosh harflar ko'rsatiladi |
| `role`, `status`, `tagline` | Hero qismidagi kasb, holat va qisqa tanishtiruv |
| `email`, `phone`, `telegram`, `location` | Aloqa ma'lumotlari |
| `about` | Men haqimda — xatboshilar ro'yxati |
| `facts` | 4 ta raqamli ko'rsatkich (raqamlar sahifada 0 dan sanaladi) |
| `experience` | Ish tajribasi (taymlayn) |
| `education` | Ta'lim va sertifikatlar |
| `skillGroups` | Ko'nikmalar guruhlari |
| `languages` | Tillar va daraja (`pct` — chiziq uzunligi, 0–100) |

### Ro'yxatga yangi element qo'shish

Mavjud blokdan nusxa olib, vergul bilan ajratib qo'ying. Masalan `experience` ichiga:

```js
{
  date:  { uz:"2020 - 2021", en:"2020 - 2021" },
  title: { uz:"Lavozim", en:"Job title" },
  org:   { uz:"Kompaniya", en:"Company" },
  points:{ uz:["Vazifa 1","Vazifa 2"], en:["Task 1","Task 2"] }
},
```

### Rasmni almashtirish

Yangi rasmni papkaga `photo.jpg` nomi bilan saqlang. Eng yaxshi natija uchun
**kvadrat** rasm ishlating (masalan 700×700) — u yumaloq ramka ichida ko'rsatiladi.

### Ranglarni o'zgartirish

Fayl boshidagi `:root{ ... }` — yorug' rejim, `html[data-theme="dark"]{ ... }` — qorong'u rejim
ranglari. Faqat `--accent` va `--accent-2` ni o'zgartirsangiz ham butun saytning ohangi o'zgaradi.

## Fayllar

| Fayl | Nima |
|---|---|
| `index.html` | Saytning o'zi — HTML, CSS va JS bir faylda |
| `photo.jpg` | Avatar rasmi (700×700) |
| `README.md` | Shu yo'riqnoma |

## Internetga joylash

**GitHub Pages:** repozitoriy sahifasida `Settings` → `Pages` → Branch: `main` → `Save`.
Bir necha daqiqadan so'ng sayt `https://<foydalanuvchi>.github.io/<repo>/` manzilida ochiladi.

**Netlify:** [netlify.com/drop](https://app.netlify.com/drop) sahifasiga papkani sudrab tashlang.

---

© Olimjon Yodgorov
