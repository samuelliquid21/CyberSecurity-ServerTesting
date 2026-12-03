# ETC UAS: Cybersecurity Assessment and Incident Response

Proyek UAS Cybersecurity. Kelompok bertindak sebagai tim Junior Cybersecurity Assessment and Incident Response untuk organisasi simulasi **EduTech Campus (ETC)**.

> Semua pengujian dilakukan HANYA di lab virtual milik kelompok (jaringan terisolasi).
> Dilarang menguji sistem atau jaringan di luar lingkungan lab ini.

---

## 1. Identitas Kelompok

- Mata kuliah: Cybersecurity
- Kelompok: [nomor/nama kelompok]
- Dosen pengampu: [nama dosen]
- Jumlah anggota: 6

Anggota dan peran:

1. [Nama] : Koordinator dan Arsitek Lab
2. [Nama] : Analis Ancaman dan Kerentanan
3. [Nama] : Security Engineer (Hardening)
4. [Nama] : SOC dan Log Analyst
5. [Nama] : Digital Forensics Analyst
6. [Nama] : Risiko, Incident Response, dan Penyusun Laporan

---

## 2. Tentang Proyek

ETC adalah kampus fiktif dengan tiga bagian: Akademik, Keuangan, dan Administrasi. ETC punya satu server pusat yang menyimpan akun pengguna dan dokumen, serta menyediakan SSH dan file sharing.

Enam masalah keamanan ETC dari soal:

1. Penggunaan password yang lemah
2. Aktivitas login gagal berulang
3. Akses tidak biasa terhadap file server
4. Perubahan file tanpa dokumentasi
5. Konfigurasi firewall belum optimal
6. Belum ada prosedur incident response

Alur proyek: **bangun lab, catat kondisi awal, assessment, hardening, simulasi insiden, analisis log dan forensik, risiko dan IR plan, laporan, presentasi.**

Pemetaan masalah ke pengujian dan bukti:

- Password lemah: uji akun dummy dan kebijakan password. Bukti: konfigurasi policy sebelum dan sesudah.
- Login gagal berulang: percobaan login SSH gagal terkontrol dari Kali. Bukti: `auth.log`, status fail2ban.
- Akses tidak biasa: coba akses folder dengan akun berbeda. Bukti: hasil akses dan log Samba.
- Perubahan file tanpa dokumentasi: ubah dokumen dummy. Bukti: log auditd dan perbandingan hash.
- Firewall belum optimal: periksa aturan awal, perbaiki. Bukti: `ufw status` dan hasil Nmap sebelum dan sesudah.
- Tidak ada incident response: susun prosedur. Bukti: dokumen IR plan.

Prinsip: **jangan mengklaim temuan tanpa bukti pengujian.**

---

## 3. Arsitektur Lab

Lab Host: laptop [nama pemilik] (Fedora 44), menjalankan VM lewat [virt-manager/KVM atau VirtualBox].

Jaringan virtual terisolasi: `etc-lab` (192.168.10.0/24)

- **ETC-SERVER** (Ubuntu Server 24.04 LTS), 192.168.10.10
  Layanan: SSH, Samba, UFW, auditd, fail2ban, system logs.
- **KALI-TESTER** (Kali Linux), 192.168.10.20
  Mesin tim keamanan untuk scan dan simulasi serangan.
- **ETC-PC** (Ubuntu Desktop, opsional), 192.168.10.30
  Simulasi komputer pegawai.

Catatan:
- Firewall bukan komputer terpisah, melainkan UFW di dalam ETC-SERVER.
- Anggota lain mengakses lab lewat Tailscale yang dipasang di Lab Host, lalu SSH.
- Tailscale hanya untuk tim mengelola, bukan jalur serangan.
- Panduan teknis lengkap ada di `1-kampus-lab/README.md`.

Akses anggota (contoh):

```
ssh -J user@IP_TAILSCALE_HOST namauser@192.168.10.10
```

Semua data di server adalah **DUMMY**. Tidak ada data asli kampus atau pribadi.

---

## 4. Struktur Folder Repo

```
ETC-UAS/
├── README.md
├── .gitignore               (kecualikan image VM, kunci privat, secret)
│
├── 1-kampus-lab/            (tempat bereksperimen, boleh coba-coba)
│   ├── README.md
│   ├── setup-lab/
│   ├── data-dummy/
│   ├── skrip/
│   ├── konfigurasi/
│   └── catatan-percobaan/
│
├── 2-log-hasil/             (bahan menyusun laporan)
│   ├── 01-proposal/
│   ├── 02-topologi/
│   ├── 03-aset/
│   ├── 04-threat-analysis/
│   ├── 05-vulnerability/
│   ├── 06-konfigurasi-keamanan/
│   ├── 07-log-analysis/
│   ├── 08-timeline/
│   ├── 09-forensik/
│   ├── 10-risk-register/
│   ├── 11-incident-response/
│   ├── 12-laporan-akhir/
│   └── bukti-mentah/
│
└── 3-presentasi-offline/    (bahan presentasi dan demo)
    ├── slide/
    ├── skrip-demo/
    ├── video-cadangan-demo/
    ├── catatan-qna/
    └── checklist-hari-h/
```

Fungsi tiap folder:

- **Folder 1, kampus-lab:** dapur percobaan. Di sini boleh salah dan coba-coba. Hasil yang sudah final dan layak jadi bukti disalin ke folder 2.
- **Folder 2, log-hasil:** bahan utama menyusun laporan. Nomor folder sama dengan output di soal. `bukti-mentah/` berisi log asli, screenshot asli, dan file hash. Jangan diedit, jangan dihapus.
- **Folder 3, presentasi-offline:** semua bahan presentasi dan demo, harus bisa berjalan tanpa internet.

---

## 5. Pembagian Tugas (6 Anggota)

Penanggung jawab utama (PJ) bukan batas pengetahuan. Semua anggota wajib memahami seluruh proyek. Setiap anggota **menulis bagian laporannya sendiri**, Anggota 6 bertugas menggabungkan dan menyeragamkan.

### Anggota 1: Koordinator dan Arsitek Lab
- Output: 01-proposal, 02-topologi, 03-aset
- Bangun VM dan jaringan, buat akun dan akses tim, isi data dummy dan kelemahan awal, ambil snapshot kondisi awal, gambar topologi (draw.io), isi inventaris aset.

### Anggota 2: Analis Ancaman dan Kerentanan
- Output: 04-threat-analysis, 05-vulnerability
- Analisis ancaman dari 6 masalah (STRIDE atau MITRE ATT&CK), scan Nmap dan Lynis (OpenVAS jika memungkinkan) pada kondisi awal, catat temuan, bukti, dampak, tingkat keparahan.

### Anggota 3: Security Engineer (Hardening)
- Output: 06-konfigurasi-keamanan
- Password policy, fail2ban, permission folder, UFW, auditd. Setiap perbaikan wajib ada bukti sebelum dan sesudah.

### Anggota 4: SOC dan Log Analyst
- Output: 07-log-analysis, 08-timeline
- Jalankan simulasi insiden terkontrol, analisis `auth.log`, log Samba, auditd, susun kronologi insiden.

### Anggota 5: Digital Forensics Analyst
- Output: 09-forensik
- Hash SHA-256 sebelum dan sesudah, metadata file (`stat`), analisis perubahan file, chain of custody. Bekerja berdampingan dengan Anggota 4.

### Anggota 6: Risiko, Incident Response, dan Penyusun Laporan
- Output: 10-risk-register, 11-incident-response, 12-laporan-akhir, dan presentasi (output 13)
- Risk register (kemungkinan x dampak), IR plan (Preparation, Detection, Containment, Eradication, Recovery, Lessons Learned), gabungkan laporan, rapikan slide dan alur demo.

---

## 6. Urutan Kerja

1. Lab dibangun (Anggota 1)
2. **Snapshot `01-kondisi-awal-vulnerable`**
3. Assessment pada kondisi awal (Anggota 2)
4. Hardening (Anggota 3)
5. Simulasi insiden dan log (Anggota 4), forensik (Anggota 5)
6. Risk register dan IR plan (Anggota 6), semua menulis bagian laporan masing-masing
7. Penggabungan laporan dan slide (Anggota 6)
8. Latihan presentasi dan demo bersama

Aturan penting: **jangan hardening sebelum assessment selesai.** Kalau tidak, temuan hilang dan bukti kosong.

Selama lab dibangun, anggota lain menyiapkan template dokumen dan mempelajari tools masing-masing.

---

## 7. Aturan Bukti dan Dokumentasi

1. Setiap aktivitas teknis dicatat (apa, kapan, siapa, hasil).
2. Setiap temuan wajib ada bukti (screenshot atau log).
3. Setiap rekomendasi harus berdasar hasil analisis, bukan dugaan.
4. Penamaan file: `TANGGAL_isi-singkat_PJ.ext`
   Contoh: `2026-12-05_nmap-scan-awal_A2.png`
5. Screenshot harus memperlihatkan waktu atau tanggal sistem.
6. Log asli disimpan utuh di `bukti-mentah/`. Analisis ditulis terpisah.
7. Jangan hapus bukti. Jika salah, buat versi baru.
8. Jangan simpan password asli, kunci SSH private, atau data asli di repo.
9. File image VM tidak dimasukkan ke repo.

---

## 8. Jadwal Pengerjaan

- Lab selesai dan snapshot awal: [tanggal]
- Assessment selesai: [tanggal]
- Hardening selesai: [tanggal]
- Simulasi, log, forensik selesai: [tanggal]
- Risk register dan IR plan selesai: [tanggal]
- Semua bagian laporan terkumpul: [tanggal]
- Laporan akhir tergabung: [tanggal]
- Latihan presentasi dan demo: [tanggal]
- Hari presentasi: [tanggal]

---

## 9. Checklist 13 Output

- [ ] 1. Project proposal
- [ ] 2. Network topology diagram
- [ ] 3. IT asset inventory
- [ ] 4. Threat analysis
- [ ] 5. Vulnerability assessment report
- [ ] 6. Security configuration evidence
- [ ] 7. Security log analysis
- [ ] 8. Incident timeline
- [ ] 9. Digital forensic analysis
- [ ] 10. Risk register
- [ ] 11. Incident response plan
- [ ] 12. Final cybersecurity assessment report
- [ ] 13. Presentasi proyek

---

## 10. Presentasi (Offline)

Durasi: 15 menit presentasi, 10 menit demo, 10 menit tanya jawab. Semua 6 anggota wajib berbicara.

Pembagian bicara (saran, satu orang satu bagian):
1. Anggota 1: latar belakang, arsitektur lab, aset
2. Anggota 2: ancaman dan hasil vulnerability assessment
3. Anggota 3: hardening dan perbandingan sebelum-sesudah
4. Anggota 4: analisis log dan timeline
5. Anggota 5: forensik digital
6. Anggota 6: risiko, IR plan, kesimpulan

Persiapan:
- Lab Host membawa VM lokal. Demo tidak butuh internet dan tidak butuh Tailscale.
- Snapshot demo disiapkan: kondisi awal dan setelah hardening.
- Slide tersedia dalam PDF.
- Video cadangan demo tersedia.
- Setiap anggota latihan menjelaskan bagian anggota lain.

Contoh alur demo 10 menit:
1. Kondisi awal: serangan login menembus password lemah
2. Tunjukkan log yang tercatat
3. Aktifkan hardening (fail2ban, ufw)
4. Ulangi serangan, tunjukkan gagal dan terblokir
5. Tunjukkan hash dan audit log untuk perubahan file

---

## 11. Referensi

- NIST SP 800-61 (Computer Security Incident Handling Guide)
- NIST SP 800-86 (Guide to Integrating Forensic Techniques)
- MITRE ATT&CK
- CVSS (FIRST.org)
- Dokumentasi resmi Ubuntu, UFW, Fail2ban, auditd, Samba
- [Tambahkan referensi lain beserta tautan dan tanggal akses]

---

## 12. Pernyataan

Laporan ini merupakan hasil pekerjaan kelompok sendiri. Seluruh pengujian dilakukan di lingkungan lab virtual yang diizinkan. Bukti pekerjaan tersimpan di repo ini dan dapat diverifikasi.
