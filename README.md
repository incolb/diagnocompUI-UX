# diagnocompUI-UX
UI/UX details of this project

## DiagnoComp Windows · UI/UX 1.0

**[Asosiy GPT / Codex uchun yakuniy promptni ochish →](START_HERE.md)**

Bu yerda DiagnoComp uchun tanlangan 15 ta uslubni joriy qilish topshirig‘i saqlanadi. Ish amaldagi Windows ilovasida bajariladi. Fayllar tayyor topshiriq va sinov namunalari bo‘lib, ilovaning bajarilganlik holatini ko‘rsatmaydi.

| Fayl | Vazifasi |
|---|---|
| [START_HERE.md](START_HERE.md) | Asosiy GPT uchun kontekst, o‘qish va bajarish tartibi |
| [DIAGNOCOMP_UI_IMPLEMENTATION_TASK.md](DIAGNOCOMP_UI_IMPLEMENTATION_TASK.md) | 13 bo‘limli texnik topshiriq, uslublar, 3D, monitoring, vizual referenslar va qabul mezonlari |
| [presets.json](presets.json) | 17 ta tanlov va 15 ta yagona ID, nomlar, miniatyura matnlari, rang va o‘lchamlar |
| [ui-scenarios.json](ui-scenarios.json) | 10 ta sun’iy sinov ssenariysi, kirish ma’lumotlari va kutiladigan natijalar |
| [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md) | 9 ish bosqichi, 13 qabul sinovi, 15 uslub kesimida natijalar va ishlash tezligi uchun bo‘sh jadval |

## Qisqa ishga tushirish prompti

```text
https://github.com/incolb/diagnocompUI-UX manzilidagi START_HERE.md ni va unda ko‘rsatilgan barcha fayllarni bir xil commitdan to‘liq o‘qi. UI-01–UI-09 ni DiagnoComp asosiy loyihasining ish rejasiga qo‘sh va amalga oshir. Barcha 15 uslubni mavjud Windows ilovasiga joriy et. Uslub almashganda tanlov, tarix, monitoring va 3D holatini saqla. QA01–QA13 ni tekshir, dalillar va ochiq bandlarni loyiha holatiga yoz.
```

## Uslublar

| ID | Uslub | ID | Uslub | ID | Uslub |
|---|---|---|---|---|---|
| D01 | Glassmorphism | D06 | Industrial UI | D11 | CAD Engineering |
| D02 | Modern Minimalism | D07 | Monochrome UI | D12 | Scientific Telemetry |
| D03 | Soft UI / Neumorphism | D08 | Linear Style | D13 | shadcn/ui Style |
| D04 | Bento Grid | D09 | Fluent Design 2 | D14 | Blueprint UI |
| D05 | Futuristic HUD / FUI | D10 | Spatial Glass | D15 | Aurora Gradient |

Neumorphism va Bento Grid ikki katalogda takrorlangan. Har biri galereyada bittadan joy oladi. ID larni sozlamalarda saqlash uchun `presets.json` ichidagi `presetId` ishlatiladi. Tashqi referenslar vizual yo‘nalishni ko‘rsatadi. Ilova barcha zarur resurslarni mahalliy paketdan olishi kerak.
