# Skills penulisan artikel jurnal untuk Claude

*[Read this in English](Home)*

Enam skill untuk menulis, memfigurkan, memoles, menyubmit, dan merevisi artikel jurnal berstandar
Q1 (Scopus/WoS) — termasuk satu yang menjalankan *systematic literature review* dari nol sampai
manuskrip siap kirim.

**Bahasa kerjanya mengikuti bahasa Anda** — tanya dalam bahasa Indonesia, dijawab Indonesia;
tanya dalam bahasa Inggris, dijawab Inggris. Bahasa naskahnya sendiri mengikuti jurnal target,
terlepas dari bahasa percakapan.

Dokumentasi ini tersedia dua bahasa: halaman Inggris di [`docs/`](Home), Indonesia di
folder ini.

> **Ingin langsung mulai?** Unduh skill-nya lalu unggah ke Claude Desktop —
> **[Pemasangan](ID-Pemasangan)** memuat tautan unduh langsung dan empat langkah bernomor.
> Tanpa git, tanpa terminal.

## Skill mana yang saya butuhkan?

Mulai dari keadaan Anda sekarang, bukan dari nama skill-nya.

| Keadaan Anda | Skill |
|---|---|
| Punya data dan hasil, belum tahu cara menyusunnya jadi artikel | **[nulis](ID-nulis)** |
| Figur Anda berakhir jadi bar chart semua, atau reviewer bilang figurnya tidak informatif | **[visualisasi-data](ID-visualisasi-data)** |
| Butuh figur sesuai spesifikasi jurnal untuk `.tex` atau `.docx` — lebar kolom, font, 300 dpi | **[visualisasi-data](ID-visualisasi-data)** |
| Draf sudah jadi tapi terasa kaku, bertele-tele, atau "berbau AI" | **[polish-manuscript](ID-polish-manuscript)** |
| Naskah dianggap selesai, mau dikirim ke jurnal | **[submit](ID-submit)** |
| Naskah pernah ditolak tanpa direview, tidak tahu kenapa | **[submit](ID-submit)** |
| Dapat keputusan *major/minor revision* dan komentar reviewer | **[revisi](ID-revisi)** |
| Mau menulis tinjauan sistematis / *systematic review* | **[slr-cowork](ID-slr-cowork)** |
| Reviewer bilang metode SLR Anda tidak dapat dipertahankan | **[slr-cowork](ID-slr-cowork)** |

Belum yakin? Lihat **[Alur kerja](ID-Alur-kerja)** — bagaimana keenamnya saling menyambung.

## Apa yang dikerjakan masing-masing

**[nulis](ID-nulis)** — *struktur*. Coaching berbasis genre analysis: membimbing per *move*,
memetakan gap → RQ → desain → hasil → kontribusi sebagai satu baris per RQ yang tembus lima
section, dan mengalibrasi seberapa berani klaim boleh dinyatakan di bidang Anda. Empat mode:
outline, menyusun section, mengaudit draf yang sudah ada, memperbaiki bagian tertentu.

**[visualisasi-data](ID-visualisasi-data)** — *figur*. Memilih bentuk visual dari apa yang satu
baris data itu *sebenarnya* — posisi di kulit kepala jadi topografi, wilayah jadi peta, studi dalam
sintesis jadi forest plot — alih-alih jatuh ke bar chart. Lalu menahan figurnya pada fidelitas data,
sebaran yang tampak, aman buta warna, dan spesifikasi cetak jurnal. Empat belas rute domain, plus
tabel struktur data supaya bidang yang tidak terdaftar tidak pernah jadi jalan buntu.

**[polish-manuscript](ID-polish-manuscript)** — *prosa*. Audit sepuluh dimensi atas draf yang
strukturnya sudah benar. Cirinya yang paling membedakan adalah **gerbang fidelitas**: tiap angka
dan sitasi yang ada sebelum penyuntingan wajib masih ada sesudahnya, atau bagian itu dikembalikan
dan dilaporkan.

**[submit](ID-submit)** — *gerbang*. Menyapu risiko desk rejection, yang mengenai 40–70% naskah
masuk dan sebagian besar kriterianya tidak menyentuh mutu ilmiah. Ia berjalan dari yang termurah
dan paling mematikan, lalu **berhenti di temuan fatal pertama**.

**[revisi](ID-revisi)** — *setelah keputusan*. Membongkar komentar reviewer jadi butir yang bisa
dilacak, memutuskan tiap butir berdasarkan argumennya alih-alih suara terbanyak, dan menulis surat
tanggapan yang hanya mengklaim perubahan yang benar-benar ada — sekaligus memberi tahu editor di
mana menemukannya.

**[slr-cowork](ID-slr-cowork)** — *tinjauan sistematis*. Sembilan tahap dari form kesepakatan
sampai manuskrip PRISMA 2020, dengan gerbang yang menangkap pertanyaan tak terjawab sejak awal dan
aritmetika yang harus rekonsiliasi. Menangani korpus doktrinal-normatif tempat instrumen klinis
tidak punya objek.

## Cakupan

**Bidang apa pun, jenis riset apa pun.** Yang berbeda antar bidang bukan langkahnya, melainkan
konvensinya — dan skill ini **memilih konvensi yang tepat alih-alih menyeragamkan**.

Langkah pertama di tiap sesi adalah menanyakan bidang dan jenis riset Anda, lalu memuat konvensi
yang sesuai. Kalibrasinya nyata, bukan basa-basi:

- **Kekuatan klaim.** Natural dan life sciences paling berani memakai *boosters* (*show*,
  *demonstrate*); matematika dan physical sciences paling hemat; humaniora paling banyak
  *hedging*. Menyeragamkannya membuat naskah terbaca salah kamar.
- **Struktur.** IMRaD bukan hukum alam. Matematika murni memakai konvensi teorema-bukti; ilmu
  komputer sering IDBRC; humaniora kerap *essay-style*. Tidak ada yang dipaksa.
- **Standar pelaporan.** Mengikuti jenis riset, bukan bidang: CONSORT, PRISMA, COREQ, SRQR,
  GRAMMS, APA JARS — dipilihkan sesuai desain yang Anda pakai.
- **Bahasa.** Percakapan mengikuti bahasa Anda; naskah mengikuti jurnal target. Keduanya
  terpisah — Anda bisa berdiskusi dalam bahasa Indonesia untuk naskah berbahasa Inggris.

Untuk korpus non-Inggris, jalur pencarian dan penilaian mutunya disesuaikan alih-alih dipaksakan
— lihat [slr-cowork](ID-slr-cowork) dan [Tanya jawab](ID-Tanya-jawab).

## Yang membedakannya

**Gerbang yang berhenti, bukan daftar yang panjang.** `submit` berjalan berurutan dari yang
termurah dan paling mematikan. Satu temuan fatal membuat sisanya tidak relevan: ia berhenti,
melaporkan, dan tidak lanjut menyisir. Percuma memoles tanda hubung pada naskah yang scope-nya
salah jurnal.

**Yang bisa dihitung, dihitung.** Akronim, ejaan, nilai p, satuan, batas kata, silang sitasi
dua arah, aritmetika kaskade PRISMA — semuanya dikerjakan skrip deterministik yang bisa Anda
jalankan ulang, bukan dinilai dari kesan.

**Sitasi tidak pernah dikarang.** Verifikasi berjenjang: MCP bila ada, lalu resolusi DOI, lalu
penandaan eksplisit **"belum terverifikasi"**. Yang tidak boleh dilanggar di ketiga tingkat:
sitasi tidak pernah dianggap benar karena "terlihat masuk akal" — kombinasi penulis-tahun-jurnal
yang tampak wajar justru pola khas sitasi karangan.

**Penyuntingan tidak boleh menghilangkan bukti.** `polish-manuscript` punya gerbang fidelitas:
tiap angka dan tiap sitasi yang ada sebelum penyuntingan **wajib** masih ada sesudahnya. Bila
hilang, bagian itu dikembalikan dan dilaporkan — bukan diperbaiki diam-diam.

**Langkah yang tak bisa dijalankan tidak dianggap lolos.** Skrip gagal jalan dilaporkan sebagai
langkah yang dilewati, bukan sebagai "naskah bermasalah". Keduanya tidak pernah dicampur dalam
satu tabel temuan — dan skill diminta menyebutkan apa yang dilewati, bukan mendiamkannya.

**Tiap skill berdiri sendiri.** Berfungsi penuh sendirian. Bila tetangganya terpasang, sebagian
langkah jadi lebih dalam — tetapi tidak ada yang macet karena skill lain tidak ada.

---

[Pemasangan](ID-Pemasangan) · [Alur kerja](ID-Alur-kerja) · [Prasyarat](ID-Prasyarat) · [Tanya jawab](ID-Tanya-jawab) · [Lisensi](ID-Lisensi)
