# DiagnoComp | 15 ta tanlanadigan UI/UX uslubini joriy qilish

**Hujjat** · DIAGNOCOMP_UI_IMPLEMENTATION_TASK.md  
**Tahrir** · 1.0 · 2026-12-14  
**Ijrochi** · DiagnoComp asosiy Windows ilovasini ishlab chiqayotgan GPT / Codex  
**Natija** · Ishlaydigan ilovada 15 ta to‘liq uslub, sozlamadan almashtirish, 3D va monitoring bilan integratsiya, tekshiruv dalillari.

**Tezkor yo‘lko‘rsatkich** · §2 tanlovlar · §4 galereya · §6–7 dizaynlar · §8–10 integratsiya · §11 sinovlar · §12 vazifalar va hisobot.

## 1. Asosiy GPT uchun topshiriq

Ushbu hujjatni to‘liq o‘qi. Vazifalarni loyihaning amaldagi ish rejasiga kirit va bosqichma-bosqich amalga oshir. Foydalanuvchi **barcha 15 uslubni** tanlagan. Har biri sozlamalarda o‘z nomi, bir xil ma’lumotga asoslangan oldindan ko‘rish namunasi va mustaqil tanlash tugmasiga ega bo‘lsin. Bir vaqtda bitta uslub faol bo‘ladi. Har biri butun ilovada ishlasin.

**Asosiy qabul ssenariysi.** Foydalanuvchi ikkita bir xil nomli videokartadan ikkinchisini tanlaydi, sensori tarixini ochadi va 3D modelda shu kartaga yaqinlashadi. So‘ng CAD Engineering’dan Aurora Gradient’ga o‘tadi. Ko‘rinish o‘zgaradi. Tanlangan karta, sensor, tarix, kamera va qidiruv saqlanadi. Kuzatuv davom etadi. Ilovani qayta ochganda tasdiqlangan uslub va ilgari saqlangan sensorlar tiklanadi.

**Muallif tasdiqlagan doira**

- Tanlangan uslublar ro‘yxati, foydalanuvchining ularni o‘zi almashtirishi va parametrik X-Ray Linear 3D bilan ishlashi.
- Har bir uslub o‘ziga xos kompozitsiya, boshqaruv shakli, tipografiya yoki materialga ega bo‘lsin. Faqat aksent rangini o‘zgartirish yetarli emas.
- Ilova kam quvvatli Windows qurilmalarida ham monitoring uchun yaroqli bo‘lsin. Aniqlangan apparatga qarab bo‘limlar, sensorlar va model moslashsin.
- Hozirgi funksiyalar, foydalanuvchi ma’lumotlari, mavjud apparat aniqlash va sensor mantiqi saqlansin.

**Muhandislik takliflari.** Quyidagi yangi ID, fayl nomi, rang kodi, o‘lcham, navbat va vaqt qiymatlari boshlang‘ich loyiha qarorlari. Ularni amaldagi arxitektura hamda o‘lchovlarga moslashtir. Farqni, sababini va tekshiruv natijasini yoz. Uslubni olib tashlash, boshqasiga qo‘shish yoki ko‘rinmas qilish doirani qisqartiradi.

**Vazifa chegarasi.** Ishni mavjud ilovada bajar. Alohida demo, statik maket yoki faqat sozlamalar galereyasi bilan yakunlama. Sensor drayverlari, yangi benchmark, yangi eksport formati, rang muharriri, internetdan mavzu yuklash va 15 uslubning barcha kombinatsiyalarini yaratish bu vazifaga kirmaydi. Loyihada mavjud funksiyalar bo‘lsa, ularni saqla.

## 2. Tanlovlar xaritasi

Dastlabki katalog **A**, raqamlash qayta boshlangan 01–50 katalogi **B** deb olindi. Chapdagi S kodlari foydalanuvchi belgilagan tartibni ko‘rsatadi. D kodi ushbu hujjatdagi dizayn raqami. Sozlamada saqlanadigan kalit — oxirgi ustundagi barqaror inglizcha ID.

| Tanlov | Asl katalog | Belgilangan nom | Dizayn | Saqlanadigan ID |
|---|---|---|---|---|
| S01 | A01 | Glassmorphism | D01 | `glassmorphism` |
| S02 | A02 | Modern Minimalism | D02 | `modern-minimalism` |
| S03 | A03 | Neumorphism | D03 | `neumorphism` |
| S04 | A04 | Bento Grid | D04 | `bento-grid` |
| S05 | A05 | Futuristic HUD / FUI | D05 | `futuristic-hud` |
| S06 | A06 | Industrial UI | D06 | `industrial` |
| S07 | A07 | Monochrome UI | D07 | `monochrome` |
| S08 | B01 | Linear Style | D08 | `linear` |
| S09 | B02 | Fluent Design 2 | D09 | `fluent-2` |
| S10 | B03 | Spatial Glass | D10 | `spatial-glass` |
| S11 | B04 | CAD Engineering | D11 | `cad-engineering` |
| S12 | B05 | Bento Grid | D04 | `bento-grid` |
| S13 | B09 | Scientific Telemetry | D12 | `scientific-telemetry` |
| S14 | B12 | Soft UI / Neumorphism | D03 | `neumorphism` |
| S15 | B13 | shadcn/ui Style | D13 | `shadcn-ui` |
| S16 | B21 | Blueprint UI | D14 | `blueprint` |
| S17 | B33 | Aurora Gradiemt → Aurora Gradient | D15 | `aurora-gradient` |

**Hisob** · 17 tanlov, 15 noyob uslub. D03 nomi galereyada **Soft UI / Neumorphism** bo‘lsin. D04 ikkala tanlovni qoplaydi. D01 va D10 alohida qoladi. Oldingi katalog raqami yolg‘iz saqlangan bo‘lsa, masalan, `01` qiymatidan A01 yoki B01 ni taxmin qilma. Faqat aniq ma’lum eski sxema bo‘yicha migratsiya qil.

## 3. Boshlashdan oldin

1. Amaldagi loyiha ildizini, ishchi holatni, `AGENTS.md`, `PROJECT_STATE.md`, vazifalar reyestri, solution, loyiha fayllari, testlar, paketlash va ishga tushirish yo‘lini aniqlab ol. Foydalanuvchi va boshqa bosqichlarning tahrirlarini saqla.
2. 2026-12-12 dagi `PROJECT_STATE.md` da WPF, .NET 8, `src/DiagnoComp/MainWindow.xaml`, `src/DiagnoComp/MainWindow.xaml.cs` va `src/DiagnoComp/Monitoring/` ko‘rsatilgan. Bu tarixiy yo‘nalish. Hujjatni tayyorlashda repozitoriyning joriy holati tasdiqlanmadi. Amaldagi kodga qarab yo‘llarni va yechimni mosla. Faqat dizayn uchun frameworkni ko‘chirma.
3. Hozirgi ilovada mavjud barcha oynalar, bo‘limlar va boshqaruvlarni inventarizatsiya qil. Qaysi fayl navigatsiya, tanlov, sensor oqimi, tarix, grafik, saqlash, til, 3D host va yopilish uchun javobgar ekanini top. Uslublar qamrovi jadvalini shu inventardan tuz.
4. O‘zgarishdan avval Release yig‘ilmasi, mavjud testlar, asosiy ekranlar va resurs sarfini qayd et. Qaysi tekshiruv bajarilmaganini ko‘rsat. Eski o‘lchovlarni yangi natijaga qo‘shma.
5. Oldingi loyihada chapda bo‘limlar, o‘rtada sensorlar, qidiruv va filtr, o‘ngda tanlangan qiymat, shkala, tarix va statistika bo‘lgan. O‘sha versiyada oxirgi 60 o‘lchov ishlatilgan. Amaldagi oynani va provayder intervalini tekshir. **60 o‘lchov** va **60 soniya** faqat vaqt tamg‘alari buni tasdiqlaganda bir ma’noni bildiradi.
6. Mavjud bo‘lsa `DIAGNOCOMP_WEB3D_TASK.md` hamda `DIAGNOCOMP_WEB3D_PACKAGE.zip` ichidagi `reference/DIAGNOCOMP_VISUAL_REFERENCE_V1.png`, `reference/DesktopDetail.webp`, `DiagnoComp_3D_Demo.html` va `tests/scenarios.json` bilan solishtir. UI uchun ushbu hujjat, apparat geometriyasi va telemetriya uchun Web 3D topshirig‘i asos bo‘ladi. Bir xil funksiyani ikki marta yozma.

**3D moduli hali tayyor bo‘lmasa**, UI ishlarini davom ettir. Bitta almashtiriladigan integratsiya nuqtasi va avtomatik testlar uchun test adapteri yetarli. Release’da 3D mavjud bo‘lmasa, oddiy apparat ro‘yxati va aniq holat ko‘rsat. Jonli 3D integratsiyasi tekshirilmaguncha tegishli bandni ochiq qoldir.

## 4. Foydalanuvchi uslubni qanday tanlaydi

Amaldagi sozlamalarda **Sozlamalar → Tashqi ko‘rinish → Interfeys uslubi** yo‘lini yarat. Menyu nomlarini ilovaning til resurslari orqali chiqar. Katalog nomlari tanish bo‘lishi uchun inglizcha saqlanishi mumkin.

| Qadam | Ko‘rinadigan natija | Amal qoidasi |
|---|---|---|
| Ochish | Faol uslub birinchi qarashda ko‘rinadi. 15 nom va miniatyura mavjud. | Joriy uslubga belgi va «Faol» yozuvi qo‘y. Faqat rangga tayanma. |
| Taqqoslash | Har kartada bir xil tarkibdagi kichik ekran, nom va bitta farqlovchi jumla bo‘ladi. | Uch xil o‘lchamdagi rang kvadratlari bilan cheklanma. Navigatsiya, model, qiymat va grafik ko‘rinsin. |
| Ko‘rib chiqish | Tanlangan uslub vaqtincha amaldagi oynaga tatbiq etiladi. | Namuna ustiga sichqoncha kelishi bilan avtomatik almashtirma. Aniq bosish yoki klaviatura tanlovi talab qilinadi. |
| Orqaga qaytish | «Bekor qilish», mos kontekstda Escape yoki tasdiqlamasdan chiqish avvalgi uslubga qaytaradi. | Oxirgi tasdiqlangan uslubga qayt. Shu vaqt ichida kelgan sensor qiymatlarini ortga qaytarma. |
| Tasdiqlash | «Qo‘llash» tanlovni shu foydalanuvchi uchun saqlaydi. | Qayta ishga tushirish talab qilinmasin. Saqlash xatosida eski tanlovni saqla, sabab va qayta urinishni ko‘rsat. |
| Keyingi ochilish | Ilova saqlangan ko‘rinish bilan ochiladi. | Noma’lum yoki buzilgan ID ilovani yiqitmasin. Mahkamlangan sensorlar va apparat sozlamalariga tegma. |
| Tiklash | «Standartga qaytarish» faqat tashqi ko‘rinish sozlamalariga ta’sir qiladi. | Loyihadagi mavjud standartni saqla. U belgilanmagan bo‘lsa, yangi foydalanuvchi uchun D09 taklif etiladi. |

Galereya zichligi oynaga qarab moslashsin. Keng holatda 3–5, juda tor holatda 1 kartadan joylashtir. Tab, Shift+Tab, strelkalar, Enter va Escape mantiqan ishlasin. Tanlangan kartaga qaytishda fokus va ro‘yxat pozitsiyasini tikla. Har miniatyura mahalliy statik tasvir yoki yengil chizma bo‘lsin. Bitta galereya 15 ta jonli monitoring yoki 3D oynasini ishga tushirmasin.

### 4.1. Holat almashishi

- `committedId` — oxirgi tasdiqlangan ID. `previewId` — faqat ko‘rib chiqish davrida mavjud. `effectiveStyle` — tanlangan uslubga tizim kontrasti, harakat va effekt cheklovlari qo‘llangan natija.
- Ketma-ket A → B → C vaqtinchalik tanlansa, bekor qilish A ga qaytadi. B kechroq yuklanib, C ni bosib ketmasin. Bekor qilish va yopilish kutilayotgan eskirgan ishni yaroqsiz qilsin.
- Yangi resurslar, kerakli kalitlar va mos layout oldindan tekshirilsin. Bitta UI yangilanishida ulansin. Istisnoda oxirgi ishlagan resurslar tiklansin. Oynani yopib qayta yaratish usulidan foydalanma.
- Yangilanishdan so‘ng navigatsiya, filtr, qidiruv, tanlangan `componentId` va `sensorId`, mahkamlanganlar, saralash, ko‘rinayotgan qator, faol tab, fokus, grafik oralig‘i va kamera saqlansin. Yangi layoutda ayni boshqaruv bo‘lmasa, uning funksional ekvivalentiga fokus ber.
- Tanlangan qurilma shu payt olib tashlansa, yangi inventar ustun. Boshqa bir xil nomli qurilmaga avtomatik ulanma. «Qurilma uzildi» holati va umumiy ko‘rinishga qaytish bo‘lsin.

### 4.2. Saqlash namunasi

Quyidagi bo‘lakni mavjud sozlamalar tizimiga moslashtir. Nomlar misol. Yangi, parallel konfiguratsiya ombori ochma.

```json
{
  "appearance": {
    "schemaVersion": 1,
    "presetId": "cad-engineering",
    "effects": "auto",
    "motion": "system"
  }
}
```

`effects` uchun `auto` va `reduced`, `motion` uchun `system` va `reduced` yetarli. Tizim cheklovi har doim hurmat qilinsin. Majburiy tizim kontrasti vaqtincha ishlaganda tanlangan ID ustiga yozilmasin. Diskka faqat tasdiqlangan qiymatlarni yoz. Mavjud sxema versiyasi, noma’lum boshqa maydonlar va avvalgi foydalanuvchi tanlovini ehtiyotkor saqla.

## 5. Barcha uslublar qamrab oladigan ekranlar

**Bir xil ma’lumot, 15 xil taqdimot.** Quyidagi vazifalarning har biri har bir uslubda topilishi va ishlashi kerak. Mavjud bo‘lmagan bo‘limni bo‘sh menyu sifatida qo‘shma.

| Ekran yoki element | Har bir uslubda saqlanadigan xatti-harakat |
|---|---|
| Bosh oyna va navigatsiya | Faol bo‘lim belgisi, oyna tugmalari, ortga yo‘l, sozlamalar va klaviatura orqali ishlash. |
| Tizim / Umumiy ko‘rinish | Aniqlangan qurilma, mavjud komponentlar, mahkamlangan sensorlar, 3D ochish yoki ro‘yxatga qaytish. |
| Sensor katalogi | Butun katalog bo‘yicha qidiruv, bo‘lim va qurilma filtri, tanlash, mahkamlash, bo‘sh natijani tozalash. |
| Sensor tafsiloti | To‘liq nom, tegishli uskuna, joriy qiymat va birlik, kuzatuv vaqti, mavjud shkala, grafik, min/o‘rtacha/max. |
| 3D ko‘rinishi | Ichki va tashqi ko‘rinish, fokus, modelni burish, yaqinlashtirish, tiklash, ro‘yxat bilan bog‘lanish. Qurilma turiga mos boshqaruvlar. |
| Sozlamalar va yordamchi oynalar | Uslub tanlash, dialoglar, menyular, tooltip, filtr ro‘yxati, bildirishnoma, bo‘sh va xatolik holatlari. |
| Mavjud boshqa bo‘limlar | Faqat amaldagi funksiyalarni shu vizual tilga mosla. Eksport mazmunini yoki o‘lchov hisobini tashqi ko‘rinish bilan o‘zgartirma. |

**Kenglikka moslashish.** Boshlang‘ich tavsiya — mijoz sohasi kengligini DIP da o‘lcha. 1200 dan boshlab uch ish maydoni, 840–1199 da ixcham navigatsiya va ikkita asosiy maydon, 840 dan pastda bitta asosiy ko‘rinish va qaytish yo‘li. Amaldagi minimal oynani hurmat qil. Real matn va DPI natijasiga ko‘ra chegaralarni tuzat. Jadval o‘z ichida siljishi mumkin. Butun oyna bo‘ylab gorizontal siljish, qirqilgan birliklar va yopilib qolgan tugmalar bo‘lmasin.

**Yangilanadigan ro‘yxatlar.** Foydalanuvchi pastdagi jadvalni ko‘rayotganda yangi sensor qo‘shilsa, ko‘rib turgan qatori joyida qolsin. Statistika yangilanishi klaviatura fokusini yoki foydalanuvchining tanlovini tortib olmasin.

**Komponent holatlari.** Tugma, menyu, tanlash maydoni, qator va interaktiv kartalarda odatiy, hover, bosilgan, tanlangan, klaviatura fokusi va o‘chirilgan holatlarni ajrat. Yuklanish, bo‘sh natija, xato, qo‘llab-quvvatlanmaslik va eskirgan o‘lchov alohida ko‘rinsin. Filtr, ro‘yxat, grafik, dialog va Web 3D fokuslari bir-birining klaviatura buyruqlarini egallamasin.

## 6. Vizual tizim va boshlang‘ich parametrlar

Uslub uchta narsani birga belgilaydi. Birinchisi fon, matn va chiziqlar ranglari. Ikkinchisi sirt, interval, tipografiya va boshqaruv shakli. Uchinchisi esa foydalanuvchi avval qaysi ma’lumotni ko‘rishi va keyingi tafsilotga qanday o‘tishi. Umumiy komponentlardan foydalan, har uslub uchun alohida monitoring oynasi nusxasini yaratma.

### 6.1. Ranglar

Quyidagi HEX qiymatlar DiagnoComp uchun taklif etilgan **yaxlit fonlar**. Ular referens mahsulotlarning rasmiy brend palitrasi sifatida talqin qilinmasin. `Background` — oyna, `Surface` — kontent, `Text` — asosiy matn, `Muted` — ikkilamchi matn, `Accent` — faol holat, `OnAccent` — faol fondagi matn.

| Dizayn | Background | Surface | Text | Muted | Accent | OnAccent |
|---|---|---|---|---|---|---|
| D01 | `#101B32` | `#203551` | `#F1F7FF` | `#C0D4EC` | `#8BDEFF` | `#102237` |
| D02 | `#F7F8FA` | `#FFFFFF` | `#19212D` | `#536171` | `#155AC5` | `#FFFFFF` |
| D03 | `#E6ECF3` | `#E6ECF3` | `#172C43` | `#465B70` | `#1853A1` | `#FFFFFF` |
| D04 | `#10141C` | `#1C2330` | `#F5F8FC` | `#B7C4D4` | `#8BE3C3` | `#0C2820` |
| D05 | `#071319` | `#10232E` | `#E6F9FF` | `#A4C6D2` | `#69DEF5` | `#082029` |
| D06 | `#DDE3E7` | `#F4F6F7` | `#18242D` | `#40515D` | `#07557A` | `#FFFFFF` |
| D07 | `#111111` | `#202020` | `#FAFAFA` | `#BBBBBB` | `#F2F2F2` | `#151515` |
| D08 | `#101114` | `#191A1F` | `#F1F2F5` | `#ACAFBA` | `#B3B7FF` | `#191A30` |
| D09 | `#F0F4F9` | `#FFFFFF` | `#1C222B` | `#536173` | `#005FB8` | `#FFFFFF` |
| D10 | `#182536` | `#2D4056` | `#FFFFFF` | `#DBE6F4` | `#EAF5FF` | `#1D3042` |
| D11 | `#1A2028` | `#28313C` | `#F0F5FA` | `#B7C4D1` | `#74BFFF` | `#112739` |
| D12 | `#111317` | `#1B1F26` | `#F2F3F5` | `#B9C1CC` | `#86D9AA` | `#09271D` |
| D13 | `#FAFAFA` | `#FFFFFF` | `#18181B` | `#5C5C66` | `#18181B` | `#FFFFFF` |
| D14 | `#0D2746` | `#14385D` | `#F1F8FF` | `#BAD1EA` | `#A8DEFF` | `#092641` |
| D15 | `#111328` | `#20243F` | `#F8F8FF` | `#C5C8E5` | `#BFB6FF` | `#191632` |

### 6.2. Umumiy resurslar

- Umumiy kalitlar kamida `Background`, `Surface`, `SurfaceRaised`, `Text`, `Muted`, `Border`, `FocusRing`, `Accent`, `OnAccent`, `Selected`, `OnSelected`, `Warning`, `Critical`, `Unavailable`, `ChartGrid`, `ChartSeries`, `SceneFrame` ni qoplasin. Mavjud ekvivalent nomlarni ishlat. Aksent rangi ogohlantirishni anglatmasin.
- Asosiy shrift loyiha shriftiga mos bo‘lsin. Windows uchun boshlang‘ich shrift sifatida `Segoe UI` taklif etiladi. Texnik teng enli satrlar uchun mavjud bo‘lsa `Cascadia Mono`, keyin `Consolas`, so‘ng tizimdagi mos shrift. O‘zbekcha harflar, kirill, `°C`, minus, o‘nlik ajratgich va birliklarni tekshir.
- Boshlang‘ich o‘lchamlar DIP da. Oddiy matn 14, yordamchi matn 12–13, bo‘lim nomi 20–24, asosiy qiymat 28–40. Foydalanuvchi matn o‘lchamini oshirganda qayta joylashtir. Sonlarda imkon bo‘lsa bir xil enli raqamlar ishlat. Yangilanishda qiymat va birlik yonidagi tugmalar siljimasin.
- Maketni 4 DIP modul bilan tuz. Oraliqlar 4, 8, 12, 16, 24, 32. Quyidagi D kartalarida **R** — panel burchagi radiusi, **P** — ichki bo‘shliq, **H** — odatiy sensor qatorining boshlang‘ich balandligi. H matn yoki sensorli boshqaruv talabida oshishi mumkin.
- Asosiy ikonkalar bir oiladan, optik o‘lchami 16–20 DIP. Tugmaning bosiladigan sohasi ikonkaning o‘zidan kattaroq bo‘lsin. Faqat rasmli amallarga tushunarli nom va klaviatura orqali kirish ber.
- Holatning turi matn va belgi orqali ham anglashilsin. Oddiy matn uchun kamida 4.5:1, yirik matn va muhim boshqaruv chegaralari uchun kamida 3:1 kontrastni dizayn mezoni sifatida ol. Shaffof materialdagi haqiqiy yig‘ma fon, gradientning eng noqulay qismi, fokus halqasi va grafik chiziqlarini alohida tekshir. Bu mezonlar desktop mahsuloti uchun ichki maqsad, avtomatik sertifikat emas.

## 7. Har bir uslubning alohida topshirig‘i

Referenslardan ko‘rsatilgan xususiyatni ol. Havoladagi brend, logotip, narxlar, marketing matni, navigatsiya bo‘limlari yoki begona apparat rasmlari ilovaga ko‘chmasin. Nomlar katalogdagi tanlovni tanib olish uchun saqlanadi. Hech bir havola ilova ishlashi uchun tarmoq bog‘liqligiga aylanmasin.

### D01 · Glassmorphism

**R 16 / P 18 / H 38.** [Funnel Analytics Dashboard](https://dribbble.com/shots/27523418-Glassmorphism-Funnel-Analytics-Dashboard) — shaffof sirt, qatlam chegarasi va fonni ajratish.

- **Kompozitsiya.** Chap menyu, markazdagi ish maydoni va sensor tafsilotlari bir tekislikda turadi. Orqadagi rang sirt chetlarida yengil seziladi. Har qatorga alohida shisha berma.
- **GPU.** Videokarta tanlanganda o‘ng panel sarlavhasi, katta qiymat va grafik yangilanadi. Model uchun alohida tiniq ichki maydon ajrat. Shishani model ustiga yoyma.
- **Yengil rejim va qabul mezoni.** Blur o‘chsa, D01 yaxlit paneli, yorug‘ yuqori qirra va ajratilgan fon qoladi. O‘qilishi fon tasviriga bog‘liq bo‘lmasin. D10 dan farqi — doimiy ustunlar.

### D02 · Modern Minimalism

**R 8 / P 24 / H 42.** [Minimal Dashboard](https://dribbble.com/shots/27010307-Minimal-Dashboard) — ochiq joy, sarlavha va asosiy son ierarxiyasi.

- **Kompozitsiya.** Och fonda yirik bitta asosiy qiymat, undan keyin sodda chiziqli grafik va qisqa tafsilotlar. Bloklarni asosan bo‘sh joy va bo‘lim nomi bilan ajrat. Tashqi ramka va soyalarni kamaytir.
- **GPU.** Model yonida karta nomi, tanlangan sensor va uning tarixi turadi. Ikkinchi darajali texnik xususiyatlar «Batafsil» orqali ochiladi. Qidiruv va qurilma tanlovi darhol topilsin.
- **Qabul mezoni.** Bir qarashda qaysi komponent, qaysi qiymat va qaysi birlik ekanligi ayon. D13 dagi kabi har blokni alohida kartaga aylantirma.

### D03 · Soft UI / Neumorphism

**R 18 / P 20 / H 42.** [Soft UI Dashboard Concept](https://dribbble.com/shots/9963450-Neomorphism-Soft-UI-Dashboard-Concept) — bir tusli sirt va yumshoq relyef.

- **Kompozitsiya.** Och kulrang asos va asosiy bloklar bir xil tusda. Yuqori chapdan yengil yorug‘lik, pastki o‘ngdan yumshoq soya. Faol tugma botiq, oddiy tugma biroz bo‘rtma.
- **GPU.** Model silliq hoshiyali maydonda. Shkala o‘qish uchun, bosiladigan boshqaruvlar alohida. Mahkamlangan holatni ikonka va matn ham ko‘rsatadi.
- **Yengil rejim va qabul mezoni.** Faqat yirik barqaror sirtlarda relyef. Takroriy sensor qatorlarida qimmat soya yo‘q. Soyasiz holatda ham faol, tanlangan va o‘chirilgan boshqaruvlar farqlanadi.

### D04 · Bento Grid

**R 16 / P 16 / H 36.** [Bento Grid & Dashboard](https://dribbble.com/shots/25765472-Bento-grid-dashboard-for-revops-startup) — turli o‘lchamdagi modullarning bitta to‘rga mosligi.

- **Kompozitsiya.** Keng ekranda 12 ustunli to‘r. Birinchi qatorda model 7, faol sensor moduli 5 ulush. Keyingi qatorda to‘rttagacha teng ixcham modul. Mavjud bo‘lmagan karta olib tashlanadi va qolganlari qayta joylashadi. Tor holatda bir ustun.
- **GPU.** GPU kartasini bosish model fokusini va faol sensor modulini yangilaydi. Ikki GPU bitta karta ostida aniq tanlovli ro‘yxat yoki ikkita mustaqil modul orqali ochiladi. Qolgan sensorlar to‘liq katalogda saqlanadi.
- **Qabul mezoni.** Yangi o‘lchov kelgani uchun kartalar tartibi sakramaydi. Keraksiz bo‘sh katak, uydirma sensor va har kartada alohida 3D renderer bo‘lmasin.

### D05 · Futuristic HUD / FUI

**R 3 / P 12 / H 34.** [Network Cockpit × FUI](https://dribbble.com/shots/23744111-Network-Cockpit-x-FUI) — texnik belgilar, maydon qirralari va ixcham o‘lchovlar.

- **Kompozitsiya.** To‘q fon, ingichka moviy chiziqlar, qisqa burchak belgilari, yuqorida holat tasmasi va yonlarda texnik qiymatlar. Monospace faqat raqam, ID va o‘lchovlarda.
- **GPU.** Faol detalga qisqa ko‘rsatkich chizig‘i va nom biriktir. Yetarli joy bo‘lsa yuklama va boshqa tasdiqlangan sensorlarni ko‘rsat. Chiziqlar to‘qnashsa ikkilamchi yozuvlarni yon ro‘yxatga o‘tkaz.
- **Qabul mezoni.** Doimiy skaner, miltillash, soxta raqamlar, aylanadigan dekorativ halqalar va kuchli neon bo‘lmasin. Har bir shkala o‘lchovga ega. Kam harakat rejimida tanlov darhol yangilanadi.

### D06 · Industrial UI

**R 3 / P 12 / H 38.** [Smart Factory Dashboard](https://dribbble.com/shots/26160280-Smart-Factory-Dashboard-Robotics-Analytics-Monitoring) — texnik holat va asboblar guruhlari.

- **Kompozitsiya.** Yuqori holat satri, chap qurilmalar ro‘yxati, markazda model yoki sensor jadvali, o‘ngda aniq nomlangan qiymatlar. Sarlavha va birliklar ustun bo‘yicha tekislanadi.
- **GPU.** Sensor holati qiymat yonida, uzilish sababi tafsilotda beriladi. Yuqori yuklama, ogohlantirish va manba xatosi uch xil matn va belgi bilan ajratiladi.
- **Qabul mezoni.** Bezak sifatida xavf ranglari ishlatilmaydi. Monitor ko‘rsatkichi foydalanuvchi bosib apparatni boshqaradigan tugmaga o‘xshamasin. Tor oynada eng muhim holat ko‘rinib tursin.

### D07 · Monochrome UI

**R 4 / P 16 / H 36.** [Monochrome Dashboard tanlovi](https://dribbble.com/search/dashboard-monochrome) — faqat oq-qora kartalar, chiziqlar va ton farqlarini o‘rgan.

- **Kompozitsiya.** Qora, oq va kulrang sirtlar. Tanlangan qator invert qilinadi yoki aniq vertikal belgi bilan ajratiladi. Grafiklarda uzluksiz, punktir, marker va bevosita nomlardan foydalan.
- **GPU.** Model tashqarisidagi sensor qiymatlari monoxrom. 3D V1 ichida tasdiqlangan semantik ranglar saqlanadi. Ularga qo‘shimcha ravishda tanlov konturi va yuqori yuklama matni bo‘lsin.
- **Qabul mezoni.** Ekranni kulrang ko‘rinishga o‘tkazganda ham faol qator, fokus, nosoz sensor va yuklamasi yuqori karta farqlanadi. D07 faqat umumiy rangni olib tashlaydigan filtr bo‘lmasin.

### D08 · Linear Style

**R 6 / P 12 / H 32.** [Linear interfeys tahlili](https://linear.app/now/behind-the-latest-design-refresh) — yon panel, tablar, nozik bo‘linish va ikkilamchi matn.

- **Kompozitsiya.** Grafit fon, past kontrastli dekorativ ajratgich, ixcham chap menyu va tekis sensor satrlari. Asosiy urg‘u ma’lumot va tanlovda. Matn kontrastini pasaytirma.
- **GPU.** Yon panel tanlangan kartani ochiq saqlaydi. Markazda 3D yoki ro‘yxat, o‘ngda ixcham tarix va min/o‘rtacha/max. Qidiruv natijasi Enter bilan ochiladi, ortga qaytishda fokus avvalgi satrga qaytadi.
- **Qabul mezoni.** Katta sensor katalogida klaviatura bilan yurish qulay. Har satr uchun yirik karta, gradient yoki qalin soyali konteyner ishlatilmaydi.

### D09 · Fluent Design 2

**R 8 / P 16 / H 40.** [Microsoft NavigationView](https://learn.microsoft.com/en-us/windows/apps/develop/ui/controls/navigationview) va [Windows materiallari](https://learn.microsoft.com/en-us/windows/apps/design/signature-experiences/materials) — moslashuvchan navigatsiya va sirtlar.

- **Kompozitsiya.** Windows’ga mos chap navigatsiya, faol qatorning ingichka belgisi, aniq sarlavha va o‘qilishi oson guruhlar. Tor oynada navigatsiya ixchamlashadi. Tizim fokus va oynani boshqarish odatlarini saqla.
- **GPU.** Mos bo‘lim va qurilma tanlovi yoritiladi. Tafsilotlar odatiy satr va ochiladigan guruhlar orqali beriladi.
- **Qabul mezoni.** WPF bo‘lsa, mavjud resurslar va boshqaruvlar bilan yarat. Mica faqat mos platformada, Acrylic o‘rinli vaqtinchalik sirtlarda. Windows 10 yoki effekt o‘chirilgan holatda yaxlit fon bilan to‘liq ishlasin. WinUI’ga migratsiya shart emas.

### D10 · Spatial Glass

**R 24 / P 20 / H 42.** [Apple · Design for spatial user interfaces](https://developer.apple.com/videos/play/wwdc2023/10076/) — markaziy obyekt, sirt chuqurligi va ajratilgan boshqaruv.

- **Kompozitsiya.** Bosh obyektga maksimal joy. Pastda ixcham kapsulasimon navigatsiya va chetda bitta tafsilot paneli. Obyektni aylantirish uchun ochiq maydon qoladi. Menyu kameraga ergashmaydi.
- **GPU.** Kamera tanlangan kartaga moslashadi. Panel uni berkitadigan bo‘lsa, model chegarasini bo‘sh sohaga mosla. Tor oynada panel pastki tafsilot bo‘limiga o‘tadi.
- **Qabul mezoni.** Blur va qimmat effektlar o‘chirilganda ham suzuvchi kompozitsiya saqlanadi. Sichqoncha bilan aylantirish va panel tugmasini bosish o‘zaro to‘qnashmaydi. D01 kabi uchta doimiy shisha ustun takrorlanmasin.

### D11 · CAD Engineering

**R 2 / P 10 / H 32.** [Autodesk Fusion · Edit In Place](https://help.autodesk.com/cloudhelp/ENU/Fusion-Assemble/files/ASM-EDIT-IN-PLACE.htm) — faol va passiv detallarning ko‘rinuvchanligi.

- **Kompozitsiya.** Chapda komponentlar daraxti, markazda katta 3D maydon, o‘ngda xususiyatlar va sensorlar. Pastda joriy tanlov yo‘li. Daraxt va model bir xil ID bo‘yicha ishlaydi.
- **GPU.** Daraxtdagi ikkinchi kartani tanlash aynan shu kartani ajratadi. Korpus xiralashadi. Uning joylashuvi taxminiy bo‘lsa tegishli izoh chiqariladi. «Tizim» avvalgi umumiy rakursni tiklaydi.
- **Qabul mezoni.** Bir xil nomli ikki GPU ajratiladi. Sensor va 3D obyekt orasida teskari tanlash ishlaydi. Tekshirilmagan geometriyadan o‘lcham, masshtab yoki montaj aniqligi chiqarilmaydi.

### D12 · Scientific Telemetry

**R 4 / P 12 / H 34.** [Grafana · Nvidia GPU Metrics](https://grafana.com/grafana/dashboards/14574-nvidia-gpu-metrics/) — umumiy vaqt o‘qi va sensor panellari.

- **Kompozitsiya.** Tarix grafiklari asosiy maydonni egallaydi. Model yon panelda yoki ochiladigan bo‘limda. Bir nechta grafik tayyor bo‘lsa ularning vaqt oynasi uyg‘un. Sensor nomi, birlik va davr har panelda o‘qiladi.
- **GPU.** Tanlangan nusxaga tegishli real grafiklarni chiqar. Yuklama, chastota, harorat va quvvatdan faqat mavjudlarini ko‘rsat. Bir xil vaqt nuqtasini tekshirganda namunasi yo‘q kanalda chiziqcha chiqsin.
- **Qabul mezoni.** Turli birliklar bitta belgilanmagan o‘qda aralashmaydi. Uzilgan vaqt oralig‘i bo‘sh qoladi. Mavjud tarix bitta sensor bilan cheklansa, birinchi versiyada shu grafik va statistika ishlaydi. Boshqa kanallarga uydirma tarix berma.

### D13 · shadcn/ui Style

**R 10 / P 16 / H 36.** [shadcn/ui · Dashboard Blocks](https://ui.shadcn.com/blocks/dashboard) — bir xil komponentlar, jadval, tablar va vizual ierarxiya.

- **Kompozitsiya.** Neytral och fon, 1 DIP nozik ramka, bir xil sarlavha satri, ixcham tugma va filtrlar. Tepada asosiy qiymatlar, pastda grafik va qurilma ko‘rinishi, kerakli joyda jadval.
- **GPU.** Karta tanlovi bitta komponent kontekstini saqlaydi. «Ko‘rsatkichlar», «Tarix» yoki «3D» ochilganda sensor tanlovi yo‘qolmasin. Ma’lumotsiz tabni funksional tugma sifatida taqdim etma.
- **Qabul mezoni.** Formadagi boshqaruvlar, dialog va grafik kartalari bir xil radius va ramka tizimiga ega. Uslub uchun React, Tailwind yoki yangi brauzer oynasi qo‘shish talab qilinmaydi.

### D14 · Blueprint UI

**R 2 / P 12 / H 34.** [Deep Blue Technical UI](https://dribbble.com/shots/27215407-Industrial-Automation-Deep-Blue-Technical-UI) va [Blueprint UI katalogi](https://dribbble.com/search/blueprint-ui) — ko‘k fon, texnik to‘r va chiziqli annotatsiya.

- **Kompozitsiya.** To‘q ko‘k hoshiyada sust koordinata to‘ri. Oq va och ko‘k chiziqlar, saranjom chiqarma izohlar, chetda komponent nomlari ro‘yxati. To‘r matn yoki grafik qiymati orqasida chalg‘itmasin.
- **GPU.** Raqamlangan izoh detalning proyeksiyalangan nuqtasiga bog‘lanadi. Kamera aylanganda belgi unga ergashadi. Ustma-ust tushsa avval faol izohni saqla, boshqalarini ro‘yxatga yig‘.
- **Qabul mezoni.** To‘r o‘lchov vositasi sifatida taqdim etilmaydi. Taxminiy o‘rinlar belgilangan. D05 dagi indikatorlar o‘rniga texnik chizma tartibi ustun. Referens V1 model konturi yo‘qolmaydi.

### D15 · Aurora Gradient

**R 14 / P 18 / H 40.** [Nebula Flow](https://dribbble.com/shots/26790638-Luminex-OS-Nebula-Flow-Futuristic-Gradient-Dashboard-UI-Figma) — faqat gradientning tarqalishi va rang o‘tishlari.

- **Kompozitsiya.** To‘q asosda indigo, moviy va binafsha ranglarning keng, yumshoq o‘tishi. Masalan, `#314994` yuqori chapdan, `#53338C` o‘ngdan susayadi. Faqat fon va tashqi sarlavha zonasiga qo‘lla. Matn va grafiklar yaxlit panelda.
- **GPU.** Faol karta konturi yoki sarlavhasida yengil aksent. Harorat, yuklama va ogohlantirish ranglari gradientga aralashmaydi. 3D model ostidagi maydon barqaror qoladi.
- **Yengil rejim va qabul mezoni.** Statik gradient yoki oldindan hisoblangan fon. Doimiy harakatlanuvchi shader, jonli blur yoki zarracha oqimi yo‘q. D01 va D10 dan farqi — asosiy vizual belgi rang o‘tishi.

## 8. Integratsiya arxitekturasi

### 8.1. Mas’uliyatlarni ajratish

Quyidagi jadval mantiqiy chegaralarni belgilaydi. Shunday vazifani bajaradigan kod allaqachon bo‘lsa, o‘sha joyni kengaytir. Jadvaldagi har bir nom uchun yangi servis yoki alohida loyiha ochish shart emas.

| Mas’uliyat | Kirish va chiqish | O‘zgartirish chegarasi |
|---|---|---|
| `PresetCatalog` | 15 ta barqaror ID, nom, qisqa tavsif, ranglar, o‘lchamlar, layout, miniatyura | Ro‘yxatda bir ID bir marta. Takror kalit yoki nomuvofiq resursni test aniqlaydi. |
| `AppearanceService` | `Preview`, `Apply`, `Cancel`, `Reset`, tizim talablari | Faqat ko‘rinish va tegishli sozlamalarni boshqaradi. Sensorni ishga tushirmaydi. |
| `WorkspaceState` | Tanlangan qism, sensor, navigatsiya, filtr, tarix oralig‘i, scroll, fokus | View qayta joylashsa ham ishlashda davom etadi. |
| `Layout` va `ControlTemplate` | Bir xil buyruq va ma’lumotlarga turli kompozitsiya | Xatti-harakat va o‘lchov hisoblari XAML ko‘rinishlari orasida ko‘paytirilmaydi. |
| `ChartStyle` | Fon, o‘q, legenda, chiziq, marker, kursor | Namuna, birlik, vaqt va statistika bitta umumiy manbada qoladi. |
| `SceneAppearance` | Tasdiqlangan V1 sahna qoidalari, yordamchi yozuv, ramka, harakat va effekt sifati | Geometriya, inventar, sensor mosligi va apparat keshidan ajratilgan. |

**Joylashuvni qayta ishlatish.** D01, D02, D03, D06, D07, D08, D09, D13 va D15 uchun umumiy navigatsiya hamda tafsilot shablonidan boshlash mumkin. D04 da to‘r, D05/D10/D11/D14 da model markazidagi ish maydoni, D12 da tarixga urg‘u beradigan joylashuv ishlat. D06 va D13 ning guruh va jadval tuzilishini, D01 va D10 ning qatlam farqini saqla. Ushbu guruhlash kodni bo‘lishish uchun. Galereyada baribir 15 alohida tanlov bo‘ladi.

### 8.2. WPF tasdiqlansa

1. Loyiha tuzilmasiga mos ravishda umumiy resurslar, boshqaruv shablonlari, tematik qiymatlar va tizim kontrasti bo‘yicha ustuvor qatlamni ajrat. Masalan, `Themes/Common.xaml`, `Themes/Controls.xaml`, `Themes/Presets/`, `Themes/Accessibility.xaml`. Har bir uslub uchun `MainWindow` nusxasini yaratma.
2. Dinamik almashadigan resurslar uchun tegishli joyda `DynamicResource`, o‘zgarmas bog‘liqliklar uchun `StaticResource` ishlat. `MergedDictionaries` ichida faqat ushbu funksiyaga tegishli resurslar almashtirilsin. Resurs qidirish ustuvorligini tekshir. Barcha lug‘atlarni tozalash lokalizatsiya va boshqa oynalarni buzishi mumkin.
3. XAML tashqarisida chiziladigan grafiklar, ikonka, tooltip, kontekst menyusi va popup’lar ham yangilansin. Qattiq yozilgan ranglarni tekshir. Komponent holatini rangdan qayta hisoblama.
4. Mavjud `DataContext`, buyruqlar, ma’lumotga bog‘lanishlar va kolleksiyalarni saqla. Katta ro‘yxatda virtualizatsiyani tekshir. Qayta ishlatilgan qator oldingi qurilmaning tanlangan, mahkamlangan yoki ogohlantirish holatini olib qolmasin.
5. Katta ro‘yxatni har o‘lchovda boshdan yaratma. Faqat o‘zgargan qiymatlarni UI oqimiga birlashtirib uzat. Grafik chizilishi sensor yig‘ishni kutishga majbur qilmasin. Barcha obunalar, taymerlar va resurslar yopilganda bo‘shatilsin.
6. Mavjud WPF WebView2 hosti alohida oyna qatlamida bo‘lsa, WPF paneli uning ustida berkinishi mumkin. `Panel.ZIndex`ning o‘ziga suyanma. D05, D10 va D14 uchun avval alohida maydon yoki shu veb-sahna ichida joylashgan, tekshirilgan lokal annotatsiya variantini tanla. `WebView2CompositionControl` kerak bo‘lsa SDK, Runtime, fokus, DPI, kadr sarfi va moslikni sinab keyin joriy et.
7. Joriy platforma boshqacha bo‘lsa, ushbu mas’uliyat va qabul mezonlarini o‘sha platformaning mavjud mexanizmlariga ko‘chir. Biror referensdan foydalanish uning kutubxonasini o‘rnatish majburiyatini keltirmaydi.

### 8.3. Sozlamalar va ishonchlilik

- Mavzular faqat paketdagi ishonchli resurslardan olinsin. Sozlamadan kelgan ID oldindan ro‘yxatdan o‘tgan uslubga moslanadi. Ixtiyoriy XAML, fayl yo‘li, URL, skript yoki xom CSS yuklashga yo‘l qo‘yma.
- Saqlashda mavjud ilova sozlamalari mexanizmini qayta ishlat. Yozuv uzilsa so‘nggi yaroqli holat tiklanishi kerak. Buzilgan mavzu sababli butun konfiguratsiyani o‘chirib yuborma.
- Uchinchi tomon shrifti yoki ikonka ishlatilsa litsenziya va oflayn paketlashni tekshir. Mahsulotga tashqi brend logotiplari, referens skrinshotlari yoki shaxsiy apparat identifikatorlarini kiritma.

## 9. X-Ray Linear 3D bilan majburiy moslik

### 9.1. Model va mavzu chegarasi

**Model uchun yagona vizual etalon** — oldingi Web 3D vazifasidagi X-Ray Linear 3D / CAD Wireframe V1.0. Sahna to‘q grafit fonli, fazoviy chiziqlar ingichka, yarim shaffof. Korpus xira kulrang. Oddiy faol detal yengil och ko‘k, tasdiqlangan yuqori yuklama tegishli detalda xira qizil. Och rangli uslublarda sahna uchun alohida grafit maydon saqla. D05, D14 va D15 ning bezaklarini model materialiga yoki yuklama rangiga aylantirma.

Uslub o‘zgarganda asosan sahna hoshiyasi, asboblar joyi, yozuvlar, ko‘rsatkich chiziqlari va yordamchi grid o‘zgaradi. Tanlov uchun kontur yoki chiziq qalinligini ishlat. Yuqori yuklama rangini tanlanganlik rangi bilan bosib yuborma. OS kontrast rejimi talab qilsa, muqobil kontur, matn va belgi semantikani saqlasin. Fotorealistik tekstura, aks, ray tracing yoki uzluksiz yorug‘lik hisobi qo‘shma.

**Texnik cheklov.** Mavjud parametrik geometriya va lokal kesh barcha uslublarga umumiy. Faqat mavzu o‘zgarganda apparatni qayta aniqlash, `HardwareSnapshot.revision` ni oshirish, geometriya kalitiga `presetId` kiritish yoki WebView’ni qayta yuklash kerak emas. Oyna shakli o‘zgarsa proyeksiyani yangi o‘lchamga mosla. Foydalanuvchi tanlagan yo‘nalish, fokus va masshtab imkon qadar saqlansin.

### 9.2. Qurilmaga qarab xatti-harakat

| Vaziyat | Kutish |
|---|---|
| Desktop, diskret GPU | Ichki ko‘rinishda videokarta o‘z o‘rnida. Tanlov bilan kamera shu kartaga moslashadi. Qolgan qismlar xira konturga o‘tadi. |
| Bir xil nomli ikki GPU | Ro‘yxatda mos farqlovchi belgi bo‘lsin. Barqaror ID va tasdiqlangan sensor bog‘lanishi orqali faqat to‘g‘ri detal tanlanadi. |
| Integratsiyalashgan GPU | Unga tegishli CPU yoki chip bilan bog‘liq fokus ishlatiladi. Alohida videokarta yoki mavjud bo‘lmagan ventilyator yasalmaydi. |
| Ikki CPU, ko‘p disk, AIO | Modeldagi haqiqiy nusxalar saqlanadi. Layout torayganda yozuvlar guruhlanadi. Sovitish turi tasdiqlanmagan bo‘lsa bu aniq yoziladi. |
| Noutbuk | Bir butun ochiq tashqi model. GPU tanlanganda sensor paneli yangilanadi. Ichki detal ajratib chiqarilmaydi, butun noutbuk yuklama rangiga o‘tmaydi. |
| Model noma’lum yoki yaqin shablon | Tasdiqlangan apparat nomi va taxminiy geometriya alohida ko‘rinadi. «Konfiguratsiyaga mos taxminiy 3D model» izohini uslub yashirmasin. O‘xshash detal boshqa marka aniqlanganini anglatmaydi. |
| Joylashuv ishonchsiz yoki ziddiyatli | «Taxminiy joylashuv», «Joylashuvi noma’lum» yoki «Moslik muammosi» va sababi. Mavjud qo‘lda aniqlashtirish hamda avtomatik holatga qaytish amallari saqlansin. |
| 3D host ochilmagan, mavjud emas yoki uzilgan | 3D faqat kerak bo‘lganda yuklanadi. Xatoda oddiy ro‘yxat, tafsilot, qidiruv va monitoring ishlaydi. Mumkin bo‘lsa «Qayta urinish» ber. |

### 9.3. Tanlash, izolyatsiya va qaytish

1. Model, qurilmalar ro‘yxati va sensor tafsilotlari bitta tanlov holatiga ulanadi. Ayni `componentId` bo‘yicha tanlov navbatdagi boshqaruvga uzatiladi. Ikki tomonlama cheksiz takroriy xabarni to‘xtat.
2. «GPU» bo‘limida bir nechta adapter bo‘lsa, aynan qaysi nusxa faol ekanini ko‘rsat. Avvalgi tanlov ishonchli bo‘lmasa, umumiy ro‘yxatni ko‘rsat. Nom yoki ro‘yxat pozitsiyasi bilan sensor biriktirma.
3. Modelda tasdiqlangan diskret GPU tanlanganda uning korpusi, PCB, sovitgichi va o‘z ventilyatorlari bir guruhga kiradi. Ikkinchi GPU, umumiy kabel va qo‘shni detalga uning rangi o‘tmaydi.
4. Avval yengil **half-hide** ishlat. Passiv geometriya uchun dastlabki mo‘ljal 15–25% ko‘rinuvchanlik. Modelning tabiiy shaffofligi bilan ko‘paytirib, butunlay yo‘qotib qo‘yma. **Half-blur** faqat sifati va tezligi o‘lchanganida ixtiyoriy. Faol obyekt, matn va indikator doim tiniq.
5. Oddiy rejimda fokus o‘tishi uchun boshlang‘ich mo‘ljal 180–260 ms. Harakat kamaytirilsa darhol o‘t. Ketma-ket tanlov avvalgi animatsiyani bekor qiladi. Yangi detalga o‘tilganda eski animatsiya kamerani qaytarib yubormasin.
6. «Tizim» yoki sahna fokusidagi Escape izolyatsiyani bekor qilib, saqlangan umumiy rakursga qaytadi. Home modelni sig‘diradi. Ochiq dialog, qidiruv yoki uslubni ko‘rib chiqish Escape tugmasini birinchi bo‘lib oladi. Bitta bosish ikkita holatni bekor qilmasin.

### 9.4. Host va renderer o‘rtasidagi bog‘lanish

Agar mavzu faqat WPF hoshiyasi va panelini o‘zgartirsa, veb-protokolni kengaytirish kerak emas. Veb-annotatsiya yoki grid ham o‘zgarishi kerak bo‘lsa, mavjud protokol imkoniyatini tekshir. `ready`, `scene`, `metrics`, `select`, `requestOverride`, `visibility` va `dispose` oqimlarini saqla. Yangi xabarni faqat ikki tomon qo‘llaganda uzat.

Quyidagi `appearance` xabari **taklif etilgan misol**. Bu joriy kodda mavjud API deb hisoblanmasin.

```json
{
  "version": 1,
  "type": "appearance",
  "sessionId": "example-session",
  "revision": 8,
  "appearanceRevision": 12,
  "presetId": "blueprint",
  "annotations": "leader-lines",
  "effects": "reduced",
  "reduceMotion": true
}
```

- `revision` joriy sahnaga mos. `appearanceRevision` ko‘rinish o‘zgarishlariga tegishli. Metrikalar ketma-ketligi va apparat inventari tahririga aralashma. Seans almashsa amaldagi uslub yangi sahna tayyor bo‘lganda bir marta tiklanadi.
- Yashirilgan yoki hali ochilmagan sahna uchun oxirgi zarur holatni saqla. Mavzu almashtirish sababli yashirin host yaratma. Eski renderer yangi xabarni qo‘llamasa V1 sahnasini saqlab, tashqi panelni yangila.
- Faqat ma’lum mahalliy manba, seans, versiya, ID, tur, hajm va ruxsat etilgan qiymatlarni qabul qil. WebView ichida qurilma nomlarini `textContent` orqali oddiy matn sifatida chiqar. App funksiyalarini ishga tushiradigan umumiy skript kirish nuqtasi ochma.

## 10. Sensor va grafiklarning umumiy qoidalari

| Kirish holati | Ekranda | Grafik va modelda |
|---|---|---|
| `ok`, haqiqiy nol | `0 %`, `0 W` yoki `0 RPM` | Nol haqiqiy namuna. O‘lchov diapazoniga mos chiziladi. |
| Birinchi namuna kutilmoqda | «O‘lchov kutilmoqda» | Neytral, sun’iy tarixsiz. |
| `missing` | «— · Ma’lumot yo‘q» | Grafikda bo‘shliq. Soxta nol nuqta qo‘shma. |
| `unsupported` | «Qo‘llab-quvvatlanmaydi» | Mavjud bo‘lmagan sensor avtomatik kartaga aylanmasin. Saqlangan tanlovda sabab ko‘rinsin. |
| `stale` | «Eskirgan» va oxirgi vaqt | Eski qiymat ko‘rsatilsa, uni yangi qiymatdan aniq ajrat. Joriy 3D holat neytral. |
| `error` | «O‘qish xatosi» va tushunarli sabab | Faqat tegishli kanalga ta’sir qiladi. Boshqa kanallar kuzatiladi. |

- Hamma uslubda qiymat, birlik, manba, vaqt tamg‘asi va holat bitta namuna asosida bo‘lsin. Yuqori yuklama va ogohlantirish chegaralarini UI qayta belgilamasin. V1 yuklama qoidasi mavjud telemetriya qatlamida bir marta hisoblanadi. Yuqori yuklama o‘z-o‘zidan nosozlik yoki xavf degani emas.
- O‘lchovga mos bo‘lmagan foiz halqasi yasama. Foiz uchun 0–100, boshqa birlik uchun ishonchli diapazon yoki raqam va grafik ishlat. GPU yuklamasi, VRAM bandligi, disk sig‘imi va faol vaqti alohida. Qurilmaga ishonchli bog‘lanmagan termal zonani GPU harorati deb ko‘rsatma.
- Min, o‘rtacha va max hisoblari tanlangan sensorning haqiqiy namunalariga tayansin. Yaroqli namuna bo‘lmasa chiziqcha chiqsin. Sensor o‘zgarganda avvalgisining tarixi, o‘qi yoki birligi qolmasin. Grafikda uzilishni chiziq bilan yashirma.
- Mavzu o‘zgarganda qiymatlarni saqlaydigan obyektlar, statistika oynasi va yig‘ish intervali saqlanadi. Uslubga xos grafik va jadval bir xil ma’lumotni o‘qiydi. Har bir uslub alohida taymer ochmaydi.
- Virtual tizim, ma’lumoti cheklangan qurilma, juda uzun nom va ko‘p yadroli tizimga moslanuvchan interfeys ishlat. Oldingi sinovdagi bo‘limlar yoki sensorlar sonini kodga doimiy qilib yozma.

## 11. Tezlik, moslik va tekshiruv

### 11.1. Resurs sarfi

- Faqat faol uslubning zarur resurslarini yukla. Qolganlari metama’lumot va kichik rasmlar holida tursin. Yashirin 15 ta to‘liq interfeys nusxasi, 15 ta veb-host yoki parallel chizish sikli bo‘lmasin.
- Uslub o‘zgarganda monitoring kollektorlari sonidagi o‘sish **0**, qayta apparat skanerlash **0**, faqat uslub uchun geometriya generatsiyasi **0**. 3D yoki grafikdagi haqiqiy o‘zgarish bo‘lmasa uzluksiz render sikli ishlamasin.
- Yashirilgan yoki minimallashtirilgan panelda yangi animatsiya kadrlari **0**. Mavjud fon monitoring siyosatini saqla. Oyna qaytganda oxirgi qiymatni chiqar. Oraliq animatsiyalarni ketma-ket qayta ijro etma.
- Kam quvvatli qurilmada avval blur, soya, gradient harakati va ikkilamchi bezaklarni kamaytir. Keyin 3D mayda chiziqlari, piksel zichligi va animatsiya tezligini mosla. Hech qachon apparat nusxalari soni, o‘lchov aniqligi yoki mavjud sensorlarni yashirish bilan tezlashtirma.
- Sinov usuli sifatida bir xil mashina, bir xil oynaning o‘lchami, bir xil namuna oqimi va Release build ishlat. Avval mavjud ilova, so‘ng barcha 15 uslubni 3D ochilmagan va ochiq holatda tekshir. D01, D05, D10, D12, D14 va D15 uchun aylantirish, tez almashish hamda minimallashtirishni kengaytirib sinab ko‘r.
- Boshlang‘ich sinov rejasi — qizdirishdan keyin har holatga 60 soniya, imkon bo‘lsa 3 takror. Galereyani 20 marta ochib-yop. 15 uslubni ikki to‘liq aylanada almashtir. Host va uning renderer jarayonlari bo‘yicha CPU, xususiy xotira, GPU, almashish kechikishi, faol harakatdagi kadr vaqti p95, haqiqiy namuna oralig‘i, yo‘qolgan namunalar, faol obunalar va hostlar sonini qayd qil.
- Takror sinovda saqlanib qolayotgan eski oynalar yoki obunalar, uzoq UI bloklanishi, profil almashtirish tufayli yo‘qolgan namuna va barqaror o‘suvchi resurslar sababini aniqlab tuzat. Aniq CPU, RAM yoki FPS kafolati berishdan oldin real bazaviy o‘lchov va uskunani ko‘rsat.

### 11.2. Qabul sinovlari

| ID | Amal | O‘tish sharti |
|---|---|---|
| QA01 | S01–S17 xaritasi, galereya va ID larni tekshir | 15 noyob ID, 15 ishlaydigan tanlov, 17 manba bandi. Takror nom va yetishmayotgan profil yo‘q. |
| QA02 | Har uslubni och, tasdiqla, qayta ishga tushir | Uslub va mahkamlangan sensorlar tiklanadi. D03 va D04 bittadan. |
| QA03 | A → B → C, bekor qilish, tez almashish, sozlama faylini yozish xatosi | A tiklanadi. Eski asinxron javob va buzilgan saqlash faol profilni egallamaydi. |
| QA04 | Uslubni faol qidiruv, qurilma filtri, tarix va GPU fokusida almashtir | Xuddi shu ID, filtr, tarix, birlik, aylantirish va fokus. Kuzatuv uzilmaydi. |
| QA05 | Ikkita bir xil nomli GPU, yuqori yuklama faqat ikkinchisida. So‘ng shu GPU ni olib tashla | Faqat to‘g‘ri detal ajraladi. O‘chgan kartaning qiymati qolganiga ko‘chmaydi. |
| QA06 | Noutbuk, iGPU, noma’lum model, ko‘p disk, ikki CPU, tasdiqlanmagan sovitish | Qurilma turiga mos ko‘rinish. Taxmin va dalil ajraladi. Noutbuk butun qoladi. |
| QA07 | `0`, ma’lumotsiz, eskirgan, xato va tiklangan sensorni navbat bilan ber | Matn, grafik, model va statistika mos. Yo‘q qiymat nolga aylanmaydi. |
| QA08 | WebView mavjud emas, qayta yuklandi, noto‘g‘ri seans yoki xabar yuborildi | Monitoring davom etadi. Eskirgan xabar rad qilinadi. Qayta ochishda amaldagi mavzu tiklanadi. |
| QA09 | Windows 10/11 doirasida qo‘llanadigan versiyalar, 100/125/150/200% DPI, tor oyna, monitorlararo ko‘chirish | Qator, birlik, uzun nom, tooltip, modal va 3D boshqaruvi qirqilmaydi. D10 paneli sahna ortida qolmaydi. |
| QA10 | Faqat klaviatura, Windows kontrast rejimi, kattalashtirilgan matn, kamaytirilgan harakat va barcha mavjud tillar | Fokus kuzatiladi, har bir amal bajariladi, holat rangsiz ham tushunarli. Tizim sozlamasi o‘chirilsa tanlov qaytadi. |
| QA11 | Uslublarni takror almashtir, panelni yashir, uyqudan qayt, ilovani yop | Qolib ketgan taymer, obuna, 3D jarayoni yoki yangi parallel kollektor yo‘q. |
| QA12 | Release/publish papkasini oddiy foydalanuvchi sifatida tarmoqsiz och | Resurslar, miniatyuralar, grafiklar, sozlamalar va mavjud modullar ishlab chiquvchining lokal papkasisiz ishlaydi. |
| QA13 | Dizaynlar bo‘yicha ekranlarni qiyosla | D01/D10, D02/D08/D13, D05/D11/D14, D06/D12 va D01/D15 farqlari 7-bo‘limga mos. O‘zgarish faqat rang bilan cheklanmaydi. |

**Vizual dalil.** Har D01–D15 uchun bir xil test inventari, bir xil sensor qiymatlari va bir xil kamera bilan ikkita asosiy kadr ol. Birinchisi umumiy ko‘rinish, ikkinchisi tanlangan diskret GPU. Bu 30 ta taqqoslanadigan kadr. Alohida tor ekran, noutbuk, yuqori kontrast, 3D xatosi va noaniq ma’lumot holatlarini qamrab ol. Fayl nomi namunasi — `D11_gpu-focus_1440x900_125pct.png`. Test ma’lumotlarida shaxsiy identifikatorlarni chiqarma. Vizual etalonlar birinchi marta ko‘z bilan tekshirilgandan keyin regressiya uchun ishlatilsin.

## 12. Asosiy ish rejasiga kiritish tartibi

Quyidagi raqamlarni mavjud vazifalar reyestriga moslashtir. Har bir bosqich oxirida yig‘iladigan versiya, tegishli test va o‘zgarishlar qaydi bo‘lsin. Dastlabki ikki uslub bilan arxitektura tekshiriladi. Barcha 15 uslubni amalga oshir.

| Vazifa | Bog‘liqlik | Ish va yopilish mezoni |
|---|---|---|
| UI-01 | Amaldagi kod | Repo, build, ekranlar, saqlash, sensor va 3D integratsiya xaritasi. Mavjud xatolar va bazaviy o‘lchovlar qayd etilgan. |
| UI-02 | UI-01 | Uslublar reyestri, umumiy resurslar, holat va saqlash. 17 → 15 moslik testi, noto‘g‘ri ID va qaytish testi o‘tgan. |
| UI-03 | UI-02 | D09 va D11 ishlaydi. Galereya, preview, qo‘llash, bekor qilish, qayta ochish hamda keskin farqli ikki joylashuvda tanlov saqlangan. |
| UI-04 | UI-03 | D02, D07, D08, D13 qo‘shilgan. To‘liq katalog, klaviatura, dialoglar va sensor holatlari tekshirilgan. Jami 6. |
| UI-05 | UI-03 | D04, D06, D12 qo‘shilgan. Dinamik modullar, ko‘p qurilma, filtr va tarix tekshirilgan. UI-04 bilan jami 9. |
| UI-06 | UI-03 | D01, D03, D10, D15 qo‘shilgan. Yengil rejim, kontrast va qatlamlar sinovdan o‘tgan. UI-04/05 bilan jami 13. |
| UI-07 | UI-03 | D05 va D14 qo‘shilgan. Faol izohlar, zich ma’lumot, tor ekran, kamera va matn joylashuvi tekshirilgan. Barcha guruhlar bilan jami 15. |
| UI-08 | UI-03–07 va tegishli W3D ishlari | Real 3D, sensorlar va barcha uslublar sinovi. W3D-02/04 host va tanlov, W3D-05/06 qurilmalar, W3D-07 noutbuk, W3D-08 telemetriya, W3D-09 paketlash bilan muvofiqlashtir. |
| UI-09 | UI-08 | Release, regressiya, resurs hisoboti, oflayn ishga tushirish, ochiq muammolar, foydalanish yo‘li va loyiha holati yangilangan. |

### Yakuniy hisobot shakli

1. Qisqa o‘zbekcha xulosa. Nechta profil amalda ishlaydi, qaysi bosqich tugadi, qaysi band ochiq.
2. Foydalanuvchi uchun aniq menyu yo‘li, ishga tushirish tartibi, EXE yoki publish papkasining haqiqiy yo‘li.
3. Yangilangan fayllar va vazifalari, qo‘shilgan bog‘liqliklar va sababi, real bajarilgan build/test buyruqlari va natijasi.
4. Har uslubga bitta satr. Ustunlar — `PresetId`, `Gallery`, `Apply/Restart`, `Sensors`, `3D`, `Reduced`, `DPI`, `Evidence`, `OpenIssue`. Natijani «o‘tdi», «xato», «tekshirilmagan» deb yoz. Sintetik va haqiqiy apparat sinovlarini farqla.
5. Avvalgi va yangi o‘lchovlar, apparat konfiguratsiyasi, Windows versiyasi, cheklovlar va qaytarish usuli. Windows yoki real apparatga kirish bo‘lmagan holda o‘sha sinovni muvaffaqiyatli deb belgilama.

**Yakunlash mezoni.** Bir ilova, bitta monitoring oqimi, bitta umumiy 3D integratsiyasi va 15 mustaqil tanlanadigan uslub. Har birida foydalanuvchi ayni qurilmani topadi, sensorini o‘qiydi, imkon bo‘lsa modelda ajratadi, uslubni almashtiradi va ma’lumot yo‘qotmasdan ishni davom ettiradi.

## 13. Texnik manbalar

Amaldagi SDK, paket va minimal Windows versiyasi uchun mos hujjatni qayta tekshir. Ushbu manbalar bilan 7-bo‘limdagi vizual referenslarning vazifasi turlicha.

- Microsoft Learn — [WPF resurslari](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/systems/xaml-resources-overview) va [Merged Resource Dictionaries](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/systems/xaml-resources-merged-dictionaries).
- Microsoft Learn — [WPF boshqaruvlari va virtualizatsiya](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/optimizing-performance-controls) va [tizim resurslari](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/systems/xaml-resources-how-to-use-system).
- Microsoft Learn — [WebView2 va WPF qatlamlari](https://learn.microsoft.com/en-us/microsoft-edge/webview2/platforms/wpf) va [WebView2 bilan xavfsiz xabar almashish](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/security).
- W3C — [WCAG 2.2, matn kontrasti](https://www.w3.org/TR/WCAG22/#contrast-minimum) va [grafik hamda boshqaruv kontrasti](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast).
