# PEAKS+ Kinesis

**ILMU DI BALIK SETIAP GERAK** / *THE SCIENCE BEHIND EVERY MOVE*

Pelajari tubuh, pahami gerak, tingkatkan performa / *Learn the body, understand movement, improve performance*

Modul kuliah interaktif dwibahasa (Indonesia dan Inggris) tentang anatomi, biomekanika, dan fisiologi olahraga.

*Bilingual (Indonesian and English) interactive course module on sport anatomy, biomechanics, and exercise physiology.*

## Menjalankan / Running

Situs ini statis dan tidak perlu proses build. Jalankan server lokal dari folder ini:

```
python3 -m http.server 8000
```

Lalu buka `http://localhost:8000`. Koneksi internet diperlukan untuk memuat three.js dan huruf Archivo dan IBM Plex Mono.

*Static site, no build step. An internet connection is needed for three.js and the Archivo and IBM Plex Mono fonts.*

## GitHub Pages

Settings > Pages > Deploy from a branch > `main` / `(root)`.

## Berkas / Files

| Berkas | Isi |
| --- | --- |
| `index.html` | Struktur halaman dan gaya |
| `app.js` | Navigasi, atlas, kuis, kartu istilah, mode kuliah |
| `data.js` | Otot, tabel, rujukan, kartu, soal kuis |
| `motion.js` | Gerak sendi dan latihan beranimasi |
| `train.js` | Jenis latihan, dosis, latihan tambahan |
| `biomech.js` | Model biomekanika interaktif |
| `asses.js` | Asesmen: tes fisik, reliabilitas, profil atlet, ujian praktik |
| `rekor.js` | Rekor dunia, adu cepat, profil atlet hebat |
| `situs.js` | Rencana kuliah, pencarian, sitasi yang dapat diklik, jalur belajar |
| `buku.js` | Periodisasi, beban, pembinaan jangka panjang, notasi pertandingan, pustaka |
| `rapor.js` | Rapor atlet: jaring laba-laba dan ekspor Excel |
| `protokol.js`, `tes/` | Protokol tes bergambar; gambar dirender dari model atlas (CC BY-SA 2.1 JP) |
| `lib/` | ExcelJS 4.4.0 dan JSZip 3.10.2 (MIT) |
| `kamera.js` | Live tracking: pengukur sudut sendi dari kamera, video, atau foto |
| `pose/` | MediaPipe Pose 0.5.1675469404 (Google, Apache 2.0) |
| `lecture.js` | Capaian pembelajaran, diskusi, praktikum |
| `atlas3d.js` | Penampil atlas 3D |
| `rig3d.js` | Kerangka 3D yang bergerak |
| `body.js` | Data model tubuh 3D |
| `peaks-logo.png`, `icon.png` | Logo PEAKS+ |
| `poster.webp` | Gambar beranda sebelum model 3D dimuat |

## Atribusi / Attribution

Model 3D (`body.js`, `poster.webp`) diolah dari [BodyParts3D](https://lifesciencedb.jp/bp3d/), © The Database Center for Life Science, lisensi [CC BY-SA 2.1 Japan](https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en). Model telah disederhanakan dan diwarnai. Atribusi ini harus tetap ada, dan turunan dari model harus memakai lisensi yang sama.

*3D model adapted (simplified and coloured) from BodyParts3D. Keep this attribution; adaptations of the model must carry the same licence.*
