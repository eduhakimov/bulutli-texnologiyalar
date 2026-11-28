# bulutli-texnologiyalar — QA jurnali

## Tekshiruv usullari (2026-11-28)
- Avtomatik brauzer sinovi (`sinov_brauzer.py`): har sahifa headless Chrome'da ochildi, har vidjet yechim bilan sinaldi (JS xatolar, test natijalari).
- DOM sinovi (390 px va 1280 px): konsol xatolari, buzuq rasm, target'siz tashqi havola, gorizontal toshish, © va profil havolasi.
- Statik sinov: h2 sarlavhalar fan dasturi rejasi bilan aynan mos, emoji yo‘q, Mustaqil ish bandi `kurs.py` dan aynan.
- `tekshir.py`: barcha Python/SQL yechimlari testlardan o‘tadi.
- Mazmun tekshiruvi: har bir dars to‘liq o‘qildi (fakt, test kalitlari, imlo) — agentlar topdi, men tasdiqlab tuzatdim.

## Umumiy tuzatishlar
- Mobil ekranda yuqori panel toshishi — dvigatelda tuzatildi (asos.css, dvigatel egasi).
- `data-sub="Lugʻat"` (U+02BB) → `Lug‘at` (U+2018) barcha darslarda.
- `<table>` lar `.table-wrap` ichiga olindi (telefonda gorizontal aylantirish).
- Checklist (`ul.checklist`) telefonda toshishi — dvigatel egasiga yuborildi.

## Tuzatilgan nuqsonlar
- m13: «bitta test yiqiladi» → «testlarning ko‘pchiligi yiqiladi» (4 tadan 3 tasi).
- m05: «Chiqish aynan: Xostlar: 3» standart kirish bilan zid → format namunasi «Xostlar: N».
- a08: «40 barobar» → «o‘nlab barobar» (simulyator ~57x).
- m01: «Resurslarni pul qilish» → «Resurslarni birlashtirish» (resource pooling).
- a04, a19: ichki vidjet nomlari (w-py, w-web) ko‘rinadigan matndan olindi.
- Telefonda ~20 ta jadval toshishi bartaraf etildi (.table-wrap).
## Brauzer: 36/36 sahifa JS xatosiz.
