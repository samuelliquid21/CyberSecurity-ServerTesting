# 1-kampus-lab: Panduan Teknis Lab ETC

Folder ini adalah "dapur" kelompok. Isinya panduan membangun lab, skrip, konfigurasi, dan catatan percobaan. Boleh coba-coba dan salah di sini. Hasil final yang layak jadi bukti disalin ke `../2-log-hasil/`.

> Lab ini terisolasi. Jangan arahkan scan atau serangan ke IP di luar 192.168.10.0/24.

---

## 1. Rencana IP dan Mesin

Jaringan virtual `etc-lab`: 192.168.10.0/24 (terisolasi, tanpa internet saat simulasi serangan)

- Lab Host (virbr): 192.168.10.1
- ETC-SERVER (Ubuntu Server 24.04): 192.168.10.10
- KALI-TESTER (Kali Linux): 192.168.10.20
- ETC-PC (Ubuntu Desktop, opsional): 192.168.10.30

Spesifikasi minimal per VM:
- ETC-SERVER: 2 vCPU, 2 GB RAM, 20 GB disk
- KALI-TESTER: 2 vCPU, 2-4 GB RAM, 25 GB disk
- ETC-PC: 2 vCPU, 2-4 GB RAM, 25 GB disk

---

## 2. Persiapan Lab Host (Fedora 44)

Install virtualisasi:

```bash
sudo dnf install @virtualization virt-manager
sudo systemctl enable --now libvirtd
sudo usermod -aG libvirt $USER
```

Logout dan login lagi supaya grup `libvirt` aktif.

Buat jaringan terisolasi. Simpan sebagai `etc-lab.xml`:

```xml
<network>
  <name>etc-lab</name>
  <ip address="192.168.10.1" netmask="255.255.255.0"/>
</network>
```

Tidak ada elemen `forward`, jadi jaringan ini tertutup. Aktifkan:

```bash
sudo virsh net-define etc-lab.xml
sudo virsh net-start etc-lab
sudo virsh net-autostart etc-lab
```

Saat membuat VM di virt-manager, pilih network `etc-lab`.

Catatan instalasi: karena jaringan terisolasi tidak punya internet, install paket (fail2ban, auditd, samba, dll) **saat VM masih memakai jaringan default (NAT)**, lalu pindahkan ke `etc-lab` setelah paket terpasang. Ubah ini di pengaturan NIC VM.

---

## 3. Install ETC-SERVER

1. Install Ubuntu Server 24.04 LTS. Hostname: `etc-server`. Aktifkan OpenSSH server saat instalasi.
2. Set IP statis lewat netplan (`/etc/netplan/50-cloud-init.yaml`). Cek nama interface dulu dengan `ip a`:

```yaml
network:
  version: 2
  ethernets:
    enp1s0:
      addresses: [192.168.10.10/24]
```

```bash
sudo netplan apply
```

3. Install paket:

```bash
sudo apt update
sudo apt install -y samba ufw fail2ban auditd
```

Untuk kondisi awal, **jangan aktifkan** ufw dan fail2ban dulu, dan jangan atur auditd rules.

---

## 4. Akun Dummy dan Data Dummy

Akun dummy (password lemah sengaja, hanya di lab):

- `etcadmin` (grup sudo)
- `akademik01` (grup akademik)
- `keuangan01` (grup keuangan)
- `staff01` (grup administrasi)

Buat akun dan grup:

```bash
sudo groupadd akademik; sudo groupadd keuangan; sudo groupadd administrasi
sudo useradd -m -s /bin/bash -G akademik akademik01
sudo useradd -m -s /bin/bash -G keuangan keuangan01
sudo useradd -m -s /bin/bash -G administrasi staff01
sudo useradd -m -s /bin/bash -G sudo etcadmin
echo "akademik01:password" | sudo chpasswd
echo "keuangan01:123456"   | sudo chpasswd
echo "staff01:qwerty"      | sudo chpasswd
echo "etcadmin:admin123"   | sudo chpasswd
```

Akun pribadi tiap anggota (agar jejak di log jelas): buat dengan `sudo adduser namaanggota`, dan beri kunci SSH.

Folder dan data dummy:

```bash
sudo mkdir -p /srv/etc/{akademik,keuangan,administrasi}

echo "nim,nama,prodi,ipk" | sudo tee /srv/etc/akademik/data_mahasiswa_dummy.csv >/dev/null
for i in $(seq 1 100); do
  printf "2024%04d,Mahasiswa %d,Teknik Informatika,3.%02d\n" $i $i $((RANDOM%100)) \
  | sudo tee -a /srv/etc/akademik/data_mahasiswa_dummy.csv >/dev/null
done

echo "id_staff,nama,jabatan,gaji" | sudo tee /srv/etc/keuangan/gaji_dummy.csv >/dev/null
for i in $(seq 1 100); do
  printf "STF%03d,Staff %d,Staff Administrasi,%d\n" $i $i $((4000000 + RANDOM%3000000)) \
  | sudo tee -a /srv/etc/keuangan/gaji_dummy.csv >/dev/null
done

echo "Pengumuman kampus (dummy)" | sudo tee /srv/etc/administrasi/pengumuman.txt >/dev/null
echo "Jadwal kuliah (dummy)"    | sudo tee /srv/etc/akademik/jadwal_kuliah.txt >/dev/null
```

Hash kondisi awal untuk bahan forensik:

```bash
sudo sha256sum /srv/etc/*/* | sudo tee /root/hash_kondisi_awal.txt
```

Salin juga file hash ini ke `../2-log-hasil/bukti-mentah/`.

---

## 5. Kelemahan yang Sengaja Dipasang (Kondisi Awal)

Cocokkan dengan enam masalah di soal:

1. **Password lemah:** akun dummy memakai password sederhana, tanpa password policy.
2. **Login gagal berulang:** SSH mengizinkan login password, tanpa fail2ban atau lockout.
3. **Akses tidak biasa:** folder keuangan terlalu longgar:
   ```bash
   sudo chmod -R 777 /srv/etc/keuangan
   ```
   Lalu konfigurasi share Samba untuk `/srv/etc` di `/etc/samba/smb.conf` dengan akses luas, dan buat password Samba tiap akun dengan `sudo smbpasswd -a namauser`.
4. **Perubahan file tanpa dokumentasi:** auditd terpasang tapi tanpa rules, tanpa AIDE.
5. **Firewall belum optimal:** UFW nonaktif (`sudo ufw status` menunjukkan inactive).
6. **Belum ada IR:** ditangani sebagai dokumen oleh Anggota 6.

Setelah semua siap, **matikan VM lalu ambil snapshot** bernama `01-kondisi-awal-vulnerable` (virt-manager: Manage VM Snapshots).

Snapshot yang direncanakan:
- `01-kondisi-awal-vulnerable`: sebelum assessment
- `02-setelah-assessment`: setelah scan selesai dan bukti tersimpan
- `03-setelah-hardening`: setelah perbaikan selesai
- `04-setelah-simulasi`: setelah simulasi insiden (opsional)

---

## 6. Akses Anggota Tim

Lab Host memasang Tailscale. Anggota lain memasang Tailscale di laptop masing-masing, lalu SSH lewat terminal bawaan:

```bash
ssh -J namauser@IP_TAILSCALE_HOST namauser@192.168.10.10
```

Tiap anggota membuat kunci sekali:

```bash
ssh-keygen -t ed25519
```

Pakai akun masing-masing, jangan akun bersama, supaya log menunjukkan siapa melakukan apa. PuTTY tidak wajib.

---

## 7. Aturan Pakai Bersama

1. **Hanya Anggota 3 (Security Engineer) yang mengubah konfigurasi server** pada tahap hardening, dan wajib snapshot dulu.
2. Anggota 2 melakukan scan hanya pada snapshot `01`, sebelum hardening.
3. Anggota 4 dan 5 menjalankan simulasi insiden sesuai jadwal. Kabari grup sebelum mulai agar tidak bentrok.
4. Tulis jadwal pemakaian lab di `catatan-percobaan/jadwal-lab.md` (siapa, kapan, untuk apa).
5. Sebelum eksperimen berisiko, ambil snapshot.
6. Serangan hanya dari KALI-TESTER ke ETC-SERVER di jaringan `etc-lab`.
7. Jangan install Tailscale di VM target atau Kali agar hasil scan dan log tidak tercampur.

---

## 8. Isi Sub-folder

- `setup-lab/`: catatan dan screenshot instalasi VM, jaringan, SSH
- `data-dummy/`: skrip pembuat data dan daftar akun dummy (tanpa data asli)
- `skrip/`: skrip bantu (simulasi login gagal, hash file, pengumpul log)
- `konfigurasi/`: salinan konfigurasi (`ufw`, `fail2ban`, `smb.conf`, rules auditd, `sshd_config`)
- `catatan-percobaan/`: format catatan: tanggal, siapa, apa yang dicoba, hasil, error, solusi

Template catatan percobaan:

```
Tanggal/waktu:
Anggota:
Tujuan percobaan:
Langkah / perintah:
Hasil:
Error dan solusi:
Perlu dijadikan bukti final? (ya/tidak, lokasi file)
```

---

## 9. Checklist Lab Siap

- [ ] virt-manager dan jaringan `etc-lab` aktif
- [ ] ETC-SERVER terinstal, IP 192.168.10.10
- [ ] KALI-TESTER terinstal, IP 192.168.10.20
- [ ] Akun dummy dan data dummy terbuat
- [ ] Samba, SSH berjalan dengan konfigurasi lemah awal
- [ ] Hash kondisi awal tersimpan
- [ ] Snapshot `01-kondisi-awal-vulnerable` dibuat
- [ ] Tailscale terpasang di Lab Host
- [ ] Semua anggota berhasil SSH dengan akun masing-masing
- [ ] Topologi dan inventaris aset diisi
