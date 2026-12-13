# DiagnoComp UI/UX · Qabul hisoboti

Bu bo‘sh shakl. Uni asosiy loyihadagi hisobotga mosla. Jadvaldagi har bir natijani bajarilgan ishga qarab to‘ldir. Tushuntirishlar va o‘tish mezonlari [asosiy topshiriq](DIAGNOCOMP_UI_IMPLEMENTATION_TASK.md) §11–12 da berilgan.

| Qayd | Qiymat |
|---|---|
| Topshiriq commit SHA va ilova commit SHA | — |
| Sinov sanasi, Windows versiyasi, SDK, arxitektura | — |
| Qurilma turi, CPU/GPU modeli, RAM, 3D host versiyasi | — |
| Ma’lumot manbasi · sun’iy / real qurilma | — |
| Oyna, DPI, matn kattaligi, til, quvvat rejimi | — |
| Avvalgi build, mavjud xatolar va bazaviy natijalar | — |
| Yangi build, test va publish buyruqlari, natija | — |
| Ishga tushirish, uslub tanlash, oldingi holatga qaytish | — |

**Holatlar** · NT = tekshirilmagan, PASS = dalil bilan o‘tgan, FAIL = xato, BLOCKED = aniq to‘siq bor. Har bir BLOCKED uchun sabab va keyingi amal yoz. Sun’iy adapter bilan o‘tgan sinov real qurilmada o‘tganini anglatmaydi.

## Ish rejasidagi holat

| ID | Asosiy vazifa | Holat | Kod, test yoki keyingi amal |
|---|---|---|---|
| UI-01 | Inventar va bazaviy holat | Ochiq | — |
| UI-02 | Reyestr, resurslar va saqlash | Ochiq | — |
| UI-03 | Galereya va D09, D11 | Ochiq | — |
| UI-04 | D02, D07, D08, D13 | Ochiq | — |
| UI-05 | D04, D06, D12 | Ochiq | — |
| UI-06 | D01, D03, D10, D15 | Ochiq | — |
| UI-07 | D05, D14 | Ochiq | — |
| UI-08 | Haqiqiy 3D va sensorlar | Ochiq | — |
| UI-09 | Release va topshirish | Ochiq | — |

## Uslublar kesimida

Har bir qatordagi ikkita kadr bir xil sinov inventari bilan olinadi. Kamera va ko‘rsatkichlar bir xil ssenariy bo‘yicha taqqoslansin. Dalil ustunlariga haqiqiy fayllar havolasini yoz. Nom namunasi `D11_gpu-focus_1440x900_125pct.png`. Interfeys galereyasidagi namunalar va tashqi referenslar sinov dalili bo‘la olmaydi.

| ID | PresetId | Gallery | Apply/Restart | Sensors | 3D | Reduced | DPI | Overview | GPU focus | OpenIssue |
|---|---|---|---|---|---|---|---|---|---|---|
| D01 | `glassmorphism` | NT | NT | NT | NT | NT | NT | — | — | — |
| D02 | `modern-minimalism` | NT | NT | NT | NT | NT | NT | — | — | — |
| D03 | `neumorphism` | NT | NT | NT | NT | NT | NT | — | — | — |
| D04 | `bento-grid` | NT | NT | NT | NT | NT | NT | — | — | — |
| D05 | `futuristic-hud` | NT | NT | NT | NT | NT | NT | — | — | — |
| D06 | `industrial` | NT | NT | NT | NT | NT | NT | — | — | — |
| D07 | `monochrome` | NT | NT | NT | NT | NT | NT | — | — | — |
| D08 | `linear` | NT | NT | NT | NT | NT | NT | — | — | — |
| D09 | `fluent-2` | NT | NT | NT | NT | NT | NT | — | — | — |
| D10 | `spatial-glass` | NT | NT | NT | NT | NT | NT | — | — | — |
| D11 | `cad-engineering` | NT | NT | NT | NT | NT | NT | — | — | — |
| D12 | `scientific-telemetry` | NT | NT | NT | NT | NT | NT | — | — | — |
| D13 | `shadcn-ui` | NT | NT | NT | NT | NT | NT | — | — | — |
| D14 | `blueprint` | NT | NT | NT | NT | NT | NT | — | — | — |
| D15 | `aurora-gradient` | NT | NT | NT | NT | NT | NT | — | — | — |

## Qabul sinovlari

| ID | Sinov | Natija | Manba, dalil yoki xato |
|---|---|---|---|
| QA01 | S01–S17 xaritasi, galereya va ID larni tekshir | NT | — |
| QA02 | Har uslubni och, tasdiqla, qayta ishga tushir | NT | — |
| QA03 | A → B → C, bekor qilish, tez almashish, sozlama faylini yozish xatosi | NT | — |
| QA04 | Uslubni faol qidiruv, qurilma filtri, tarix va GPU fokusida almashtir | NT | — |
| QA05 | Ikkita bir xil nomli GPU, yuqori yuklama faqat ikkinchisida. So‘ng shu GPU ni olib tashla | NT | — |
| QA06 | Noutbuk, iGPU, noma’lum model, ko‘p disk, ikki CPU, tasdiqlanmagan sovitish | NT | — |
| QA07 | `0`, ma’lumotsiz, eskirgan, xato va tiklangan sensorni navbat bilan ber | NT | — |
| QA08 | WebView mavjud emas, qayta yuklandi, noto‘g‘ri seans yoki xabar yuborildi | NT | — |
| QA09 | Windows 10/11 doirasida qo‘llanadigan versiyalar, 100/125/150/200% DPI, tor oyna, monitorlararo ko‘chirish | NT | — |
| QA10 | Faqat klaviatura, Windows kontrast rejimi, kattalashtirilgan matn, kamaytirilgan harakat va barcha mavjud tillar | NT | — |
| QA11 | Uslublarni takror almashtir, panelni yashir, uyqudan qayt, ilovani yop | NT | — |
| QA12 | Release/publish papkasini oddiy foydalanuvchi sifatida tarmoqsiz och | NT | — |
| QA13 | Dizaynlar bo‘yicha ekranlarni qiyosla | NT | — |

## Ishlash tezligi

Har bir uslub va 3D holati uchun satrni takrorla. Bir xil qurilma, vaqt, namuna oqimi va oyna o‘lchamida solishtir. Host va renderer sarfini aniq ajrat. Faol harakatdagi kadr vaqti uchun p95 ni ber. Yashirin holatda chizilgan animatsiya kadrlarini alohida sana.

| Versiya, uslub va 3D holati | Vaqt, takror | CPU %, GPU % | Private MiB | Almashish ms | Kadr p95 ms | Namuna oralig‘i, yo‘qotish | Kollektor, obuna va host soni |
|---|---|---|---|---|---|---|---|
| Bazaviy | — | — | — | — | — | — | — |
| Yangi | — | — | — | — | — | — | — |

## Topshirish

- Ishlaydigan uslublar soni va ochiq bandlar
- Tekshirilgan fayllar, o‘zgarishlar, yangi bog‘liqliklar va sababi
- Tor oyna, noutbuk, kontrast, 3D uzilishi va ma’lumot yetishmasligi bo‘yicha qo‘shimcha dalillar
- Tekshirilmagan holatlar, to‘siqlar va birinchi keyingi amal
- Loyiha reyestri hamda joriy holat yozuvi saqlangan manzil
