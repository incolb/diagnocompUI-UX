# Asosiy GPT / Codex uchun yakuniy topshiriq

**Loyiha** · DiagnoComp Windows  
**Topshiriq manzili** · [incolb/diagnocompUI-UX](https://github.com/incolb/diagnocompUI-UX)  
**Paket** · UI/UX 1.0 · 2026-12-14  
**Ish joyi** · Senga biriktirilgan amaldagi DiagnoComp ilovasi va uning mavjud vazifalar reyestri

## Vazifang

Sen DiagnoComp’ni ishlab chiqayotgan asosiy muhandissan. Foydalanuvchi 17 tanlov orqali 15 mustaqil interfeys uslubini tasdiqladi. **Barchasini mavjud ilovaga joriy et.** Foydalanuvchi sozlamadan istalgan uslubni ko‘rib chiqadi, qo‘llaydi yoki bekor qiladi. Qabul qilingan tanlov keyingi ishga tushirishda tiklanadi. Bir vaqtda bitta uslub faol. Uslub almashganda ayni uskuna, tanlangan sensor, grafik tarixi, 3D kamera va monitoring davomiyligi saqlanadi.

Bu repo dizayn topshirig‘i va sinov materiallarini saqlaydi. Asosiy kodni DiagnoComp ilovasining amaldagi loyihasida o‘zgartir. Alohida demo yaratma. Agar faqat shu paket ochilgan bo‘lsa, ish muhitidan asosiy ilovani top. Unga kirish bo‘lmasa, aynan qaysi manba yoki ruxsat yetishmayotganini ko‘rsat. Ilovani topmasdan integratsiya bajarildi deb yozma.

## 1. Paketni to‘liq o‘qi

Foydalanuvchi commit bergan bo‘lsa, barcha fayllarni o‘sha commitdan o‘qi. Aks holda `main` boshidagi commit SHA ni bir marta aniqlab, ish uchun qayd et. GitHub ulanishi, mavjud lokal nusxa yoki ilova qilingan fayllardan foydalan. Paketni yuklash ilovaning ish vaqtidagi bog‘liqligiga aylanmasin. Oldingi suhbat talab qilinmaydi.

| Tartib | Fayl | Nima olasan |
|---|---|---|
| 1 | [DIAGNOCOMP_UI_IMPLEMENTATION_TASK.md](DIAGNOCOMP_UI_IMPLEMENTATION_TASK.md) | 13 bo‘limni oxirigacha o‘qi. Tanlov xaritasi, sahifalar, holatlar, vizual referenslar, model, arxitektura va qabul mezonlari shu yerda. |
| 2 | [presets.json](presets.json) | S01–S17 ning D01–D15 ga mosligi, saqlanadigan ID, nom, galereya matni, dastlabki olti rang, o‘lchamlar va referenslar. |
| 3 | [ui-scenarios.json](ui-scenarios.json) | Avtomatik va qo‘lda tekshirishga mos sun’iy holatlar. Ularni mavjud test infratuzilmasiga mosla. |
| 4 | [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md) | UI-01–UI-09, QA01–QA13 va har bir uslub bo‘yicha hisobot shakli. Natijalarni asosiy loyihada yurit. |

Agar ko‘rish vositasi uzun matnni qisqartirsa, qolgan satrlarni ham ol. Asosiy hujjat §13 bilan tugaydi. Bir xil fayl ilovada ham, GitHub’da ham bo‘lsa, ikki marta vazifa yaratma. Foydalanuvchining yangiroq aniq ko‘rsatmasini hisobga ol. Ushbu versiyada UI talablari uchun asosiy hujjat ustuvor. JSON dastlabki qiymatlarni beradi, u tayyor ilova konfiguratsiyasi yoki qat’iy API emas. Referens havolalari ochilmasa ham §7 dagi har bir uslub tavsifi va qabul mezonlari bilan ishlash mumkin.

## 2. Mavjud ish jarayoniga qo‘sh

1. Asosiy loyihadagi ko‘rsatmalarni, ishchi daraxtni, joriy navbatni va mavjud o‘zgarishlarni tekshir. Qaysi vazifalar bajarilganini kod va test orqali aniqlab, takrorlamasdan qayta ishlat. Joriy texnologiyani loyiha fayllaridan aniqla. WPF va .NET 8 tarixiy ma’lumot.
2. §12 dagi UI-01–UI-09 ni vazifalar reyestriga kirit yoki mavjud teng bandlarga bog‘la. Oldingi vazifalar va foydalanuvchi tahrirlarini saqla. Har bir bandga dalil, holat va keyingi amal yoz. §3 bo‘yicha oldingi build, test, UI va resurs sarfini imkon qadar qayd et.
3. Reja tuzgach amaliy ishga o‘t. UI-01 va UI-02 dan so‘ng avval D09 hamda D11 bilan ikki xil joylashuvda holat saqlanishini isbotla. Keyin UI-04–UI-07 guruhlarini to‘liq bajar. UI-08 da real sensor va 3D integratsiyasini, UI-09 da Release va tarqatish holatini tekshir. Dastlabki ikki uslub oraliq nazorat nuqtasi.
4. Har bir bosqichda tegishli build va testni bajar. Xato topsang sababini tuzat va sinovni takrorla. Muhit cheklovi faqat ma’lum sinovni to‘xtatsa, qolgan ishni davom ettir. Uzilish bo‘lsa, bajarilgan ish, ochiq band, aniq fayl, natija va birinchi keyingi amalni saqla. Qayta boshlaganda shu yozuvni haqiqiy kod bilan solishtir.

## 3. Dizayn va ma’lumot shartlari

- **Uslublar.** Faqat D03 ikkala Neumorphism tanlovini, D04 ikkala Bento Grid tanlovini qoplaydi. D01 Glassmorphism va D10 Spatial Glass alohida. D15 nomi Aurora Gradient. Har uslub §7 bo‘yicha kompozitsiya, boshqaruv yoki material bilan farqlansin. Galereyada 15 ta ishlaydigan tanlov bo‘lsin.
- **Sozlamalar.** Sozlamalar → Tashqi ko‘rinish → Interfeys uslubi. Faol holatni ko‘rsat. Vaqtinchalik tanlovni oxirgi tasdiqlangan ID dan ajrat. Tasdiqlashda mavjud saqlash mexanizmini ishlat. Bekor qilish va yozuv xatosida avvalgi tanlovga qayt. OS kontrasti va kamaytirilgan harakat sozlamasini hurmat qil.
- **Bir xil funksiyalar.** Qidiruv, filtr, sensor tanlash, mahkamlash, statistika, yordamchi oynalar va klaviatura barcha uslublarda ishlasin. Uslub resurslari almashadi, apparat inventari va o‘lchov manbasi qayta yaratilmaydi. Har bir uskuna uchun tizimdan aniqlangan sensorlarni ko‘rsat. Haqiqiy nol, yo‘q qiymat, eskirgan namuna va xatoni farqla.
- **3D.** Mavjud Web 3D topshirig‘i va kodi bo‘lsa, ularni §9 bilan birga qo‘lla. Geometriya, apparatga moslash va yuklama semantikasi umumiy. UI sahna hoshiyasi, boshqaruv va izohlarni moslaydi. Bitta 3D integratsiyasi yetarli. GPU fokusida qolgan geometriyani xiralashtir, faol detalni tiniq qoldir. Noutbuk butun ko‘rinsin. iGPU uchun alohida plata qo‘shma. Faqat uslubni almashtirish sababli host, model yoki apparat skanini qayta boshlama.
- **3D hali ulanmagan bo‘lsa.** Ulanish chegarasini mavjud arxitekturaga mosla, test adapterini faqat sinovda ishlat. Amaldagi ilovada apparat ro‘yxati va sensorlar ishlasin. Real 3D qabul sinovini ochiq qoldir. Uni alohida Web 3D vazifasi bilan bog‘la. UI ishlarini davom ettir.
- **Tezlik.** Galereyada mahalliy yengil miniatyuralar ishlat. Mavjud monitoringga yangi parallel kollektor qo‘shma. Kuchsiz qurilmada avval bezaklarni kamaytir. Aniqlik, qurilmalar soni va sensor qamrovini saqla. Qayta chizishni o‘zgarishga bog‘la. Yashirin oynada bezak animatsiyalari ishlamasin.

## 4. Yakuniy nazorat

Asosiy sinovni takrorla. Bir xil nomli ikki diskret GPU ichidan ikkinchisini ID orqali tanla. Uning sensor tarixini och, modelda ajrat, D11 dan D15 ga o‘t. Ikkinchi GPU va uning sensori tanlanganicha qolsin. Yangi o‘lchov tarixga qo‘shilsin. Kamera, filtr, fokus hamda mavjud apparat bog‘lanishi saqlansin. Tasdiqlab qayta ochganda D15 va mahkamlangan sensorlar tiklansin. Ikkinchi kartani uzganda uning qiymatlari birinchisiga ko‘chmasin.

So‘ng §11 bo‘yicha 15 uslub, QA01–QA13 va 30 ta taqqoslanadigan haqiqiy ilova kadri bilan tekshir. Sun’iy sinov va real qurilma natijasini ajrat. Tekshirilmagan holatga muvaffaqiyat belgisi qo‘yma. Ochiq repoga shaxsiy identifikatorlar, lokal konfiguratsiya yoki maxfiy ma’lumot yuborma.

Yakunida asosiy loyiha holatini yangila. O‘zbekcha hisobotda ishlayotgan uslublar soni, menyu yo‘li, ishga tushirish tartibi, fayllar, build/test natijalari, dalillar va ochiq muammolarni ko‘rsat. Vazifa faqat 15 uslub mavjud DiagnoComp’da ishlashi va qabul mezonlari bo‘yicha dalillar bilan yopiladi.
