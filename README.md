# quran-app-downloads

Download files for the **Quran & Adhkar** app (Pensage Ltd). This repository holds files the app downloads once on demand. It holds no app code, keys or settings; the app's code is kept private elsewhere.

## Contents

- `indopak15/`: the Indo-Pak (Nasta'liq) printed Mushaf pages used by the app's "As printed" view, one picture per page (`p001.webp` … `p610.webp`). The pictures are cropped from the King Fahd Glorious Qur'an Printing Complex's printed Nasta'liq Mushaf and stored as ink-only images so the app can draw them in its reading themes. The app checks every file against a SHA-256 list it carries before using it.

Source: King Fahd Glorious Qur'an Printing Complex, Madinah. Credited in the app's privacy policy and terms.

Please don't change or rename these files: the app looks them up by name and checksum.
