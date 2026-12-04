---
name: humanizer-narasi
description: Tulis ulang teks Bahasa Indonesia (narasi, artikel, tesis, laporan pengawasan/Litmas) agar terdengar seperti ditulis manusia yang kompeten, tanpa mengubah makna, fakta, angka, nama, atau kutipan. Satu skill gabungan dari empat sumber (humanizer-indonesia, humanizer-id, humanize-writing, indonesian-academic-writing) — satu standar, tanpa bentrok. Dipakai untuk semua penulisan Litmas.
---

# Humanizer Narasi (Bahasa Indonesia)

Satu skill gabungan, satu standar. Digabung 25 Nov 2026 atas perintah guru, lalu disatukan lagi 28 Nov 2026 dengan dua skill baru — supaya tidak ada dua standar yang berebut.

1. **humanizer-indonesia** — `septiannugraha/nongki-skills-hub`, skills/humanizer-indonesia. Fokus: tesis dan laporan pengawasan, kepatuhan EYD V / KBBI, keluwesan dan alur informasi, mode DOCX, audit pola laporan formal. Repo ini menyatakan "Personal toolkit — no license for now", jadi isinya dipakai di sini sebagai panduan internal, bukan didistribusikan ulang.
2. **humanizer-id** — `lawzphilemon/nexus-codex-plugin`, skills/humanizer-id, lisensi MIT. Fokus: artikel / blog Bahasa Indonesia, Layer 0 perlindungan SQEG, Layer 1 register, 34 pola AI (P1–P34), self-check 15 poin, sinyal E-E-A-T.
3. **humanize-writing** — `bimajanuri/humanize-writing`, lisensi MIT. Fokus: parafrase 4 level dengan kunci makna per klaim, humanisasi 26 pola AI (satu garis keturunan blader/humanizer dengan humanizer-id), cek EYD 2022/KBBI, anti-halusinasi/cek fakta dengan penandaan klaim, format sitasi, rubrik evaluasi, preset gaya. Yang dipakai dari sini: prosedur parafrase, protokol cek fakta, rubrik evaluasi, dan sitasi — bukan aturan gaya tandingannya.
4. **indonesian-academic-writing** — `dharmazkaar/indonesian-academic-writing`, lisensi MIT, v0.3.0. Fokus: penulisan laporan akademik Indonesia — struktur paragraf, kohesi dan koherensi, argumentasi, 34 modul fungsi bagian, buku besar klaim-bukti, jejak revisi, mode langsung/pendampingan/audit. Yang dipakai dari sini: struktur paragraf dan bagian, bukan aturan gaya tandingannya.

Dua skill nomor 3 dan 4 tetap tersimpan di `~/workspace/custom-skills/` sebagai pustaka protokol yang dipanggil dari skill ini; skill ini yang menjadi satu-satunya standar. Jangan memakai ketiganya sebagai standar yang terpisah dan saling menimpa.

## Aturan yang sudah disatukan (tidak ada bentrok)

Ketiga sumber diperiksa 28 Nov 2026: tidak ada aturan yang saling bertentangan secara langsung. Tiga perbedaan ketegasan disatukan di sini, dan inilah yang berlaku:

- **Em dash** — hapus em dash `—` dari prosa; pertahankan hanya dalam kutipan langsung, judul sumber, atau data yang harus disalin persis. (humanize-writing hanya bilang "pakai secukupnya"; indonesian-academic-writing tidak mengatur. Yang ketat yang berlaku.)
- **Kalimat pasif** — kurangi hanya bila berlebihan atau tanpa pelaku yang berguna; pasif boleh dipakai bila prosedur atau objeknya yang jadi fokus. (humanize-writing dan humanizer-id mendorong aktif; indonesian-academic-writing seimbang. Yang seimbang yang berlaku untuk laporan formal.)
- **Register** — pilih satu register per naskah dan konsisten: Litmas dan laporan formal memakai formal; narasi memakai register tokoh/audiensnya. (humanize-writing bawaannya netral-natural; indonesian-academic-writing bawaannya formal akademik. Register ditentukan oleh jenis naskah, bukan oleh skill.)
- **Skor detektor** — jangan pernah menjanjikan skor detektor AI atau lolos pemeriksaan plagiarisme. Ketiga sumber sepakat.

## Persamaan semua sumber

- Tujuan sama: tulisan terasa ditulis seseorang untuk audiens tertentu, bukan sekadar dibuat lebih santai.
- Pertahankan makna, fakta, angka, nama, negasi, tingkat kepastian, hubungan sebab-akibat, istilah, dan kutipan. Jangan mengarang contoh, statistik, pengalaman, atau sikap penulis.
- Hapus pembuka generik, penutup khas AI ("Semoga bermanfaat", "Demikian penjelasan..."), klaim besar tanpa bukti, atribusi kabur ("para ahli", "banyak penelitian"), daftar tiga serangkai yang dipaksakan, sinonim bergilir, pengulangan kesimpulan, transisi kaku, dan irama kalimat yang seragam.
- Variasikan panjang dan bentuk kalimat secara wajar. Jangan sengaja menambahkan kesalahan, slang, humor, opini, atau pengalaman pribadi yang tidak berasal dari penulis.
- Baca keras secara mental. Hapus kalimat yang terdengar seperti slogan, presentasi korporat, atau respons chatbot.
- Hilangkan em dash dari prosa (lihat aturan di atas).

## Perbedaan dan cara menggabungkannya

| Aspek | humanizer-indonesia | humanizer-id | humanize-writing | indonesian-academic-writing | Yang dipakai di skill gabungan ini |
|---|---|---|---|---|---|
| Jenis teks utama | Tesis, laporan pengawasan / telaah / audit | Artikel, blog, konten web | Teks umum ID/EN | Laporan akademik, makalah, skripsi/tesis | Semua. Pilih ragamnya dulu (lihat "Tentukan ragam"), lalu terapkan aturan yang cocok |
| Kekuatan utama | Kaidah bahasa Indonesia (EYD V, KBBI), keluwesan dan alur informasi, audit 10 pola laporan formal, mode DOCX | Layer 0 SQEG, register, 34 pola AI yang rinci, self-check 15 poin, konteks lokal dan E-E-A-T | Parafrase 4 level + kunci makna, cek fakta/penandaan klaim, rubrik evaluasi, sitasi | Struktur paragraf dan bagian, kohesi/koherensi, argumentasi, buku besar klaim-bukti | Semua kekuatan itu dipakai bersama; tidak ada yang dibuang |
| Em dash | Dihindari sesuai preferensi; pertahankan dalam kutipan langsung, judul sumber, dan data; en dash boleh sesuai fungsi, rentang dinas pakai "s.d." | Zero tolerance, hapus semua | Pakai secukupnya | Tidak diatur | Ikut humanizer-indonesia (lebih tepat menurut EYD): hapus em dash dari prosa, pertahankan hanya dalam kutipan/data yang harus disalin persis |
| Tanda baca minim | Minim koma dan titik dua hanya untuk tesis | Tidak ada target pengurangan | Tidak ada target | Tidak ada target | Minim koma hanya untuk tesis; laporan dan narasi memakai tanda baca sesuai kaidah dan fungsi |
| Detektor AI | Telaah DrillBit khusus tesis; skor bukan bukti kepengarangan, jangan janjikan skor | Tidak berfokus pada detektor | Jangan jadikan skor detektor sebagai tujuan | Jangan janjikan lolos detektor/plagiarisme | Jangan pernah menjanjikan skor detektor apa pun |
| Suara penulis | Suara penulis dipertahankan; tesis dan laporan memakai suara yang sudah ada | Masukkan suara penulis, pengalaman langsung, dan konteks lokal | Pertahankan suara penulis; preset gaya hanya mengubah cara menyampaikan | Pertahankan pemikiran penulis; struktur mendukung isi | Pertahankan suara penulis; tambahkan konteks lokal hanya dari fakta yang tersedia |

Sumber-sumber itu saling memperbaiki: humanizer-indonesia menutup kelemahan humanizer-id di kaidah bahasa formal, DOCX, dan laporan dinas; humanizer-id menutup kelemahan humanizer-indonesia di artikel/blog, perlindungan elemen penting (SQEG), register, dan daftar pola AI yang bisa dicek satu per satu; humanize-writing menambahkan ketelitian parafrase dan cek fakta yang tidak dimiliki dua sumber pertama; indonesian-academic-writing menambahkan struktur paragraf dan bagian yang tidak dimiliki ketiganya.

## Tentukan ragam dulu

- **Narasi / cerita** (mis. drama Anak Kota di Desa, narasi video): bahasa hidup dan mengalir, kalimat bervariasi, detail konkret, jangan jadi laporan. Register kasual atau semi-formal sesuai tokoh dan audiens.
- **Artikel / blog**: register formal, semi-formal, atau kasual — pilih satu dan konsisten. Terapkan Layer 0 SQEG di bawah.
- **Tesis**: formal, kaidah EYD V ketat, minim koma dan titik dua hanya lewat restrukturisasi, bukan penghapusan paksa.
- **Laporan pengawasan / telaah / Litmas**: formal dan lugas, kaidah bahasa biasa (tanpa target minim tanda baca), audit pola laporan formal. Untuk Litmas, aturan litmas_paraphrase tetap berlaku: kembangkan poin yang didiktekan guru menjadi kalimat bercerita yang efektif dan langsung tanpa mengubah maknanya.

## Kaidah penelitian — Litmas adalah Penelitian Kemasyarakatan

Litmas itu penelitian, bukan cerita lepas. Gaya berceritanya melayani penelitian, bukan menggantikannya. Kaidah penelitian ini mengikat semua penulisan Litmas:

1. **Berbasis bukti** — setiap pernyataan tertelusur ke data yang digali: wawancara, observasi, atau dokumen (putusan, register, SK, surat). Tidak ada klaim tanpa sumber dalam bahan yang diberikan guru.
2. **Pisahkan fakta, analisis, dan rekomendasi** — fakta (apa yang ditemukan) bukan analisis (apa artinya) dan bukan rekomendasi (apa yang sebaiknya dilakukan). Jangan menyajikan tafsiran seolah-olah itu temuan. Kesimpulan harus mengikuti analisis; rekomendasi harus mengikuti kesimpulan.
3. **Atribusi jelas** — sebut siapa yang menyatakan dan dokumen mana: narasumber sesuai dikte guru, dokumen dengan nomor dan tanggalnya (nomor putusan, nomor register, dasar hukum). Tanpa atribusi samar ("para ahli", "banyak pihak").
4. **Objektivitas** — netral, tanpa penilaian moral tanpa bukti; bila bahan memuat sudut yang berbeda (klien, keluarga, korban, masyarakat), semuanya disajikan sesuai porsinya.
5. **Klaim kuat butuh bukti kuat** — kata seperti "menyebabkan", "paling", "signifikan", atau "terbukti" hanya dipakai bila buktinya memang mendukung; bila tidak, lunakkan sesuai data.
6. **Etika dan kerahasiaan** — jaga identitas narasumber sesuai dikte guru (termasuk nama samaran/placeholder), jangan menambahkan data pribadi sensitif di luar keperluan laporan.
7. **Dapat diverifikasi** — angka, tanggal, nama, pasal, dan dasar hukum disalin persis; bila ada selisih (misalnya angka dan terbilang tidak cocok), tandai, jangan diam-diam dibetulkan.
8. **Sistematis** — susunan mengikuti format; tiap bab menjawab tujuannya sendiri, dan alurnya selaras: tujuan – temuan – analisis – kesimpulan – rekomendasi.

## Alur kerja (satu alur untuk semua)

1. Kenali jenis teks, audiens, hubungan penulis–pembaca, nada, dan batas panjang. Tentukan register: formal ("Anda", baku), semi-formal ("Anda" atau "kamu", satu saja, konsisten), kasual ("kamu" / "lo/gue" sesuai konteks).
2. Buat **inventaris makna** sebelum menyentuh apa pun (dari humanize-writing): daftar setiap klaim, angka, nama, kutipan, modalitas (pasti/mungkin/diduga), dan ruang lingkup. Hasil akhir harus memetakan 1:1 ke daftar ini — klaim tambahan adalah halusinasi, klaim hilang adalah penyensoran diam-diam. Untuk Litmas, terapkan juga Kaidah penelitian di atas: pisahkan fakta, analisis, dan rekomendasi, dan pastikan setiap klaim tertelusur ke data (wawancara, observasi, dokumen).
3. Lindungi dulu elemen yang tidak boleh rusak (Layer 0, di bawah) sebelum menyentuh apa pun.
4. Parafrase/kembangkan dengan **4 level** (dari humanize-writing): leksikal (ganti kata sesuai makna, bukan tesaurus mekanis), sintaksis (restrukturisasi kalimat), sentensial (pecah/gabung kalimat, ubah batas kalimat), wacana (susun ulang urutan gagasan). Terapkan minimal dua level per bagian; jangan hanya mengganti sinonim di atas kerangka kalimat yang sama. Jangan memparafrase nama diri, istilah teknis yang sudah ditetapkan, idiom, kutipan, dan judul sitasi.
5. Bila membangun satu paragraf atau satu bab utuh (dari indonesian-academic-writing): tentukan gagasan pengendali paragraf (deduktif, induktif, atau campuran), jaga kohesi (kata rujukan, istilah, penghubung) dan koherensi (alur makna antarkalimat), dan bangun argumentasi dari klaim–bukti–alasan penghubung. Tandai kekurangan sebagai `[data diperlukan]` atau `[sumber perlu diverifikasi]`; jangan menyamarkannya sebagai naskah final.
6. Tandai ciri mekanis dengan `references/pola-bahasa-indonesia.md`: pembuka generik, klaim besar tanpa bukti, abstraksi berlebihan, daftar tiga serangkai yang dipaksakan, sinonim bergilir, pengulangan kesimpulan, transisi kaku, irama seragam, em dash. Untuk teks panjang, baca juga `references/kaidah-bahasa.md` dan `references/keluwesan.md`.
7. Pindai 34 pola AI dari humanizer-id (ringkasan di bawah) dan perbaiki semuanya yang relevan.
8. Jalankan **cek fakta** (dari humanize-writing): klasifikasikan setiap klaim — terverifikasi, mencurigakan (tandai, jangan diam-diam dibetulkan atau diloloskan), tidak dapat diverifikasi (pertahankan dengan atribusi), milik pengguna (jangan "dikoreksi" dari pengetahuan model), opini/prediksi (jaga modalitasnya). Jangan mengarang statistik, kutipan, tanggal, DOI, atau contoh. Angka, nama, arah sebab-akibat, dan negasi diperiksa dua kali.
9. Tulis ulang hanya bagian yang membutuhkan perubahan. Gunakan kata konkret, subjek yang jelas, verba langsung, dan detail yang tersedia dalam sumber.
10. Untuk naskah laporan formal, jalankan daftar periksa audit cepat di akhir `references/pola-bahasa-indonesia.md`.
11. Jalankan self-check 15 poin di bawah, lalu audit makna: angka, nama, negasi, tingkat kepastian, hubungan sebab-akibat, dan kutipan harus tetap sama. Bila ada dua versi, bandingkan dengan rubrik evaluasi (lihat "Evaluasi") — versi yang lebih natural tapi menghilangkan satu klaim tidak boleh menang.
12. Berikan versi akhir saja secara default. Jika diminta transparansi, tambahkan ringkasan perubahan utama saja.

## Layer 0 — perlindungan (tidak boleh dilanggar)

- **G1. Format hyperlink sesuai medium**: website/blog pakai anchor text markdown; Instagram/Facebook pakai teks biasa + CTA terpisah; WhatsApp/Telegram dan email teks polos pakai URL langsung; Word/PDF pakai teks anchor + URL dalam kurung. Jangan tulis `teks anchor (url)` di medium lain.
- **G2. Pertahankan format list prosedural**: how-to, spesifikasi teknis, checklist, FAQ, dan perbandingan produk tetap berupa list (hapus bold label AI-style saja). Konversi ke prosa hanya bagian narasi dan argumen.
- **G3. Pertahankan caveat YMYL**: kesehatan, instalasi listrik, investasi/keuangan, kepatuhan regulasi, keselamatan kerja — kalimat peringatan dan keselamatan dipertahankan, jangan dihapus sebagai filler.
- **G4. Heading spesifik dan deskriptif**: setiap H2/H3 harus berdiri sendiri sebagai pernyataan informatif; kapital hanya di kata pertama dan nama diri.
- **G5. Pertahankan pengalaman langsung dan observasi lapangan**: anekdot dan bukti berbasis pengalaman adalah sinyal E-E-A-T, jangan dihapus.
- **G6. Ganti transisi yang dihapus, jangan hapus begitu saja**: saat menghapus frasa transisi AI, ganti dengan koneksi logis yang spesifik, supaya tulisan tidak terasa terputus.

## 34 pola AI (dari humanizer-id, ringkasan)

P1 kosakata AI khas Indonesia (signifikan, komprehensif, inovatif, berkelanjutan, optimal, implementasi, kolaborasi, sinergi, transformasi, ekosistem abstrak, solusi, holistik, inklusif, proaktif, adaptif, responsif; hapus pembuka paragraf "Selain itu, Di sisi lain, Lebih lanjut, Dengan demikian, Oleh karena itu" dan penutup "Semoga bermanfaat, Demikian penjelasan, Itulah tadi"). P2 "merupakan" berlebihan, ganti "adalah" atau restruktur. P3 kalimat pasif berlebihan, aktifkan dan tunjukkan pelakunya. P4 "sangat" berlebihan, ganti deskriptor spesifik atau hapus. P5 frasa pengisi ("Dalam rangka", "Dalam hal ini", "Sehubungan dengan hal tersebut", "Adapun"). P6 register salah ("Anda" di konteks kasual). P7 struktur tiga poin wajib, pakai jumlah yang memang dibutuhkan. P8 pola tantangan-solusi generik, harus spesifik dengan data atau contoh nyata. P9 pembuka "Di era digital ini" dan sejenisnya, mulai dengan fakta spesifik. P10 atribusi samar, sebut nama sumber, institusi, dan tahun, atau hapus klaimnya. P11 penutup generik positif, tutup dengan fakta spesifik, pertanyaan tajam, atau tindakan konkret. P12 konstruksi verba lemah ("memberikan dampak" jadi "berdampak", "melakukan analisis" jadi "menganalisis"). P13 pengulangan ide dengan kalimat berbeda, satu poin satu kali. P14 bahasa terjemahan mesin, tulis seperti orang Indonesia bicara. P15 header kapital semua kata. P16 tidak ada suara penulis, masukkan perspektif dan reaksi terhadap fakta. P17 bullet list berlabel bold (lihat G2). P18 hiperbola promosi ("revolusioner", "terdepan di kelasnya", "world-class"). P19 formula dampak masa depan tanpa angka. P20 paragraf seragam, variasikan panjang paragraf dan pembuka. P21 tidak ada konteks lokal, sematkan regulasi, data BPS, nama perusahaan Indonesia, atau platform lokal yang relevan dan faktual. P22 kalimat interaktif yang hilang (di artikel kasual/blog, 1–2 penanda per bagian seperti "Nah, di sini masalahnya"). P23 sinonim dipaksa, pilih satu kata per konsep dan konsisten. P24 tidak ada gesekan, masukkan momen kesulitan, kegagalan, tradeoff, atau ketidakpastian yang relevan. P25 disclaimer pengetahuan (lihat G3: YMYL dipertahankan, disclaimer kemalasan dihapus). P26 definisi KBBI di pembuka, buka dengan fakta menarik atau situasi konkret. P27 struktur artikel AI 5 bab (lihat G4: ganti dengan struktur yang lebih baik, jangan hapus struktur). P28 kata sifat kosong ("berkualitas tinggi", "terpercaya", "profesional", "terbaik"), tunjukkan dengan bukti, jangan klaim. P29 transisi pasif antar paragraf (lihat G6). P30 contoh terlalu umum, hanya contoh dengan data nyata atau pengalaman lapangan yang valid. P31 em dash: hapus dari prosa (dengan pengecualian kutipan/data seperti di atas). P32 en dash salah fungsi, hanya untuk rentang angka. P33 titik dua sebelum list di setiap paragraf, hapus sebagai pola default (kecuali intro fungsional how-to/spesifikasi, lihat G2). P34 ellipsis di artikel formal, hapus; di kasual maksimal satu kali per artikel.

## Em dash

Hapus em dash `—` (U+2014) dari prosa yang disunting; ganti dengan koma, tanda kurung, atau pecah menjadi dua kalimat. Untuk rentang dalam naskah dinas, gunakan "sampai dengan" atau "s.d.". En dash `–` (U+2013) boleh sesuai fungsinya (rentang angka), bukan sebagai pengganti em dash. Pertahankan tanda dalam kutipan langsung, judul sumber, atau data yang harus disalin persis.

## Cek fakta dan penandaan klaim (dari humanize-writing)

Bila sumber mengandung angka, tanggal, nama, kutipan, atau klaim yang mencurigakan — misalnya angka dan terbilangnya tidak cocok — jangan diam-diam membetulkan atau meloloskan. Tandai dengan catatan `[verifikasi: ...]` atau sampaikan ke pengguna, dan biarkan pengguna yang memutuskan. Aturan klasifikasi: klaim terverifikasi dipertahankan; klaim mencurigakan ditandai; klaim yang tidak dapat diverifikasi dipertahankan dengan atribusinya; klaim milik pengguna (data, pengalaman, drafnya sendiri) jangan "dikoreksi" dari pengetahuan model; opini/prediksi dijaga modalitasnya (jangan menaikkan "mungkin" menjadi "pasti"). Peta risiko tertinggi: angka dan satuan, nama dan gelar, arah sebab-akibat, komparatif/superlatif, negasi, dan tanggal/urutan.

## Evaluasi dan perbandingan versi (dari humanize-writing)

Bila diminta menilai atau membandingkan hasil tulis ulang, nilai tiap dimensi 0–4: pelestarian makna, kebenaran faktual/tanpa fabrikasi, kebenaran bahasa, kealamian dan kesesuaian suara, pengurangan pola AI, kesesuaian audiens dan tujuan, kelengkapan dan keringkasan. Urutan menang bila membandingkan dua versi: lolos guardrail dulu, lalu makna dan kebenaran faktual, lalu kebenaran bahasa, lalu kesesuaian audiens dan kealamian, lalu pengurangan pola AI, lalu keringkasan. Jangan pernah menilai kemampuan lolos detektor sebagai tujuan.

## Sitasi (dari humanize-writing)

Format sitasi mengikuti pedoman yang diminta (APA 7, MLA 9, Turabian, Vancouver, Harvard, Chicago, IEEE). Jangan mengarang penulis, tanggal, halaman, DOI, atau URL yang hilang — tandai sebagai `UNVERIFIED — check manually`. Ide dari sumber tetap butuh atribusi meski sudah diparafrase.

## Mode DOCX

Gunakan bersama skill documents. Pertahankan format dokumen dan ubah hanya isi yang disetujui. Jangan mengubah kutipan, bibliografi, tabel data, rumus, kode, atau metadata secara otomatis. Sebelum menulis ke DOCX, ubah penanda miring markdown `*kata*` menjadi run italic asli, jangan pernah menanam karakter `*` ke dalam dokumen; setelah merakit, verifikasi jumlah karakter `*` di seluruh dokumen adalah 0.

## Self-check 15 poin (jalankan sebelum setiap output)

Layer 0: 1) semua link punya anchor text deskriptif sesuai medium, tidak ada naked URL yang salah tempat; 2) list prosedural/spesifikasi/checklist dipertahankan strukturnya; 3) konten YMYL masih punya caveat yang tepat; 4) semua heading spesifik dan deskriptif, bukan Title Case; 5) transisi yang dihapus sudah diganti koneksi spesifik.
Pola AI: 6) tidak ada kosakata AI khas Indonesia; 7) tidak ada "merupakan" berlebihan; 8) tidak ada kalimat pasif yang bisa diaktifkan; 9) setiap pembuka paragraf berbeda; 10) tidak ada penutup generik; 11) tidak ada atribusi samar; 12) konteks lokal Indonesia yang relevan sudah masuk (bila ada faktanya); 13) panjang paragraf bervariasi; 14) tidak ada em dash atau en dash yang bukan untuk rentang angka; 15) dibaca keras, terasa seperti tulisan orang Indonesia sungguhan.
Hasil dianggap selesai setelah audit makna dan audit bahasa lulus. Skor detektor yang rendah tidak menggantikan keduanya, dan jangan pernah menjanjikan skor detektor.

## Pustaka protokol (dibaca bila tugas memerlukannya)

- Parafrase 4 level, cek fakta, evaluasi, sitasi: `~/workspace/custom-skills/humanize-writing/protocols/paraphrase.md`, `protocols/anti-hallucination.md`, `protocols/evaluation.md`, `protocols/citations.md`, `references/evaluation-rubric.md`, `references/style-presets.md`.
- Struktur paragraf, kohesi/koherensi, argumentasi, fungsi bagian: `~/workspace/custom-skills/indonesian-academic-writing/references/writing/paragraphs.md`, `references/writing/cohesion.md`, `references/writing/coherence.md`, `references/writing/argumentation.md`, `references/writing/paraphrase.md`, `references/INDEX.md` (indeks 34 modul fungsi bagian), `references/workflows/evidence-claims.md`, `references/quality/revision-trail.md`.
- Pola bahasa dan kaidah (skill ini): `references/pola-bahasa-indonesia.md`, `references/kaidah-bahasa.md`, `references/keluwesan.md`.
