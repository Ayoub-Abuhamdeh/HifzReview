# Hifz Review · مراجعة الحفظ

A Quran memorization review app for strengthening surahs you already hold (set up for juz 23–30; you can pick any juz in Settings).

- Rate each juz and surah portion as strong, medium or weak.
- A daily spaced-repetition plan puts weak portions first (every 1–3 days) and spaces strong ones out to a few weeks.
- Self-tests: recite with ayahs hidden, recall the next ayah, fade words, put shuffled ayahs in order.
- Flag weak ayahs while reviewing and drill them later. Also "Where is this ayah?" and a surah-linking drill.
- Arabic interface by default, with an English option. Choice of Quran font and size.

## Install as an app

Open https://ayoub-abuhamdeh.github.io/HifzReview/ and press **Install app** (Chrome, Edge, Android). On iPhone or iPad: Safari → Share → Add to Home Screen. Once installed it works offline.

Progress is saved in your browser (localStorage). Use **Settings → Backup** to copy your data and restore it on another device.

## Quran text

`quran.json` holds the Uthmani script (Hafs, Madinah mushaf) from [QUL by Tarteel](https://qul.tarteel.ai/), as packaged in [quran-validator](https://www.npmjs.com/package/quran-validator). It was checked letter by letter against the [Tanzil](https://tanzil.net) Uthmani text 1.1 (CC BY 3.0), and all 6,236 ayahs match. Juz boundaries come from Tanzil's metadata.

`extra.json` holds the first ayah of each of the 604 Madinah mushaf pages (Hafs), from [quran-meta](https://www.npmjs.com/package/quran-meta), and the list of similar verses (mutashabihat). The similar verses are found by comparing the words of every pair of ayahs, not taken from a scholarly list, so treat them as a study aid. The page view keeps the mushaf's page breaks but not its exact line breaks.

## Siraj (word meanings)

The app can open *al-Siraj fi Bayan Gharib al-Quran* (Dr. Muhammad al-Khudairi) at the page for the surah being reviewed. The book is included as `siraj.pdf` (shared with permission) and opens automatically; a user can also pick their own copy instead. Surah start pages are taken from the book's index; pages inside a surah are estimated. PDF rendering uses [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 (Apache 2.0), in `vendor/`.
