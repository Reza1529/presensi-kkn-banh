# Panduan Presensi KKN Otomatis

Aplikasi ini melakukan presensi KKN secara otomatis lewat **GitHub Actions** — tidak perlu deploy ke server atau VPS mana pun. Cukup isi akun, dan presensi berjalan sendiri setiap pagi.

> **Status bawaan: MATI.** Run terjadwal hanya jalan kalau repo variable `PRESENSI_ENABLED` bernilai `true` — lihat bagian **1b** di bawah. Tombol **Run workflow** manual tetap bisa dipakai kapan saja.

## Cara Kerja

1. GitHub Actions menjalankan workflow setiap hari pada **pukul 06.00 WIB** (cron `0 23 * * *` UTC).
2. Setiap desa **tidak langsung** dikerjakan — program menunggu **acak 20–90 menit** lebih dulu (bisa diatur lewat `village_wait_min` / `village_wait_max`).
3. Desa dikerjakan **satu per satu (berurutan)**, dan urutan desanya juga diacak.
4. Setelah selesai, hasil tersimpan sebagai berkas `result.json` (artifact) di halaman run GitHub Actions.

```
06.00 WIB ──▶ [tunggu acak 20–90 mnt] ──▶ desa 1 ──▶ [tunggu acak 20–90 mnt] ──▶ desa 2 ──▶ selesai
```

---

## 1. Mengisi Akun

Akun ditulis di `config.yaml`, bagian `users` — satu entri per mahasiswa:

```yaml
users:
  nama.username:
    password: "password-anda"
    location: ketos   # harus cocok dengan salah satu nama di bagian locations
```

- `location` menentukan desa dan titik presensi. Jika dikosongkan, otomatis memakai `default_location`.
- Di `config.yaml` sudah ada dua akun contoh (`contoh.satu`, `contoh.dua`) — tiru saja formatnya.

Ada dua cara memasang akun asli:

### Cara A — Langsung di `config.yaml`

Edit bagian `users` dengan akun asli, lalu ubah `dry_run: false`.

> ⚠️ **Lakukan cara ini hanya jika repo dijadikan PRIVATE**, karena password tertulis polos di dalam file.

### Cara B — Lewat GitHub Secret `CONFIG_YAML` (disarankan)

Dengan cara ini password tidak pernah tersimpan di repo:

1. Salin seluruh isi `config.yaml`, ganti akun contoh dengan akun asli, dan ubah `dry_run: false`.
2. Buka repo di GitHub → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**.
3. Isi **Name**: `CONFIG_YAML`, dan **Secret**: tempel seluruh isi file tadi → **Add secret**.

Saat workflow berjalan, isi secret ini otomatis menimpa `config.yaml`. Jadi kalau mau ganti akun, cukup ubah secret-nya — tidak perlu commit apa pun.

---

## 1b. Menyalakan / Mematikan Presensi Otomatis (SATU KATA)

Run terjadwal harian hanya berjalan jika repo variable **`PRESENSI_ENABLED`** bernilai `true`. Ini saklar ON/OFF-nya — satu kata, tanpa ubah kode:

**Menyalakan:**
1. Buka repo → **Settings** → **Secrets and variables** → **Actions** → tab **Variables**.
2. Ubah nilai variable `PRESENSI_ENABLED` menjadi `true` (atau buat baru: **New repository variable**, Name: `PRESENSI_ENABLED`, Value: `true`).
3. Selesai — run terjadwal berikutnya (pukul 06.00 WIB) otomatis jalan.

**Mematikan:**
- Ubah nilainya jadi `false`, atau hapus variable-nya. Run terjadwal berikutnya akan dilewati (status *skipped* di tab Actions).

> Tombol **Run workflow** manual tetap berfungsi kapan pun — walau status MATI — jadi uji coba tidak pernah terblokir.

---

## 2. Menjalankan Manual (Uji Coba)

1. Buka tab **Actions** di repo.
2. Klik workflow **presensi** di sidebar kiri.
3. Klik **Run workflow** → pilih perintah (`kkn` / `logbook` / `all`) → **Run workflow**.

Selama `dry_run: true`, tidak ada login sungguhan — aman untuk uji coba.

---

## 3. Mengubah Jadwal

Jadwal ada di `.github/workflows/presensi.yml`, pada baris `cron`. Formatnya **UTC**, sedangkan WIB = UTC+7:

| Ingin berjalan pada (WIB) | Tulis di cron |
|---------------------------|-----------------|
| 06.00 | `0 23 * * *` |
| 05.30 | `30 22 * * *` |
| 07.15 | `15 0 * * *` |

> Catatan: GitHub sering menjalankan cron beberapa menit terlambat, jadi anggap jadwalnya perkiraan. Waktu tunggu acak per desa tetap berjalan setelah workflow terpicu.

## 3b. Mengaktifkan Presensi Program (Logbook)

Selain presensi kehadiran harian (kkn), ada **presensi program kegiatan** (logbook — Program Utama/Bantu di logbook KKN). Run harian bisa mengerjakan keduanya sekaligus — atur lewat `schedule.command` di `config.yaml` (atau di secret `CONFIG_YAML`):

```yaml
schedule:
  command: "all"     # kkn + presensi program (disarankan)
#   command: "kkn"      # presensi kehadiran saja
#   command: "logbook"  # presensi program saja
```

Tidak perlu ubah kode atau workflow — cukup satu kata di config (di secret `CONFIG_YAML` bila memakai Cara B). Alternatif lain: buat repo **variable** bernama `CRON_COMMAND` (Settings → Variables → Actions → New repository variable) berisi `kkn` / `logbook` / `all` — nilainya mengalahkan `schedule.command`.

> Catatan: presensi program diposting saat run berjalan (pagi hari), bukan di dalam jendela waktu kegiatannya. Jika suatu saat SIMASTER menolak posting di luar jendela waktu, lihat kolom `detail` di `result.json` dan gunakan tombol Run workflow manual dengan pilihan `logbook` pada jam kegiatan.

---

## 4. Mengatur Waktu Tunggu Antar Desa

Di `config.yaml`, bagian `settings`:

```yaml
settings:
  village_wait_min: 20   # tunggu minimum (menit) sebelum tiap desa
  village_wait_max: 90   # tunggu maksimum (menit) sebelum tiap desa
```

Perkiraan durasi total ≈ jumlah desa × waktu tunggu maksimum. GitHub membatasi satu job maksimal 6 jam — dengan 3 desa × 90 menit masih aman (± 4,5 jam).

---

## 5. Melihat Hasil

1. Buka tab **Actions** → klik run yang paling baru.
2. Scroll ke bawah ke bagian **Artifacts** → unduh `result`.
3. Isi `result.json` kira-kira seperti ini:

```json
{
  "results": [
    { "username": "budi", "feature": "kkn", "status": "ok", "detail": "ketos" }
  ]
}
```

Arti `status`:

| Status | Arti |
|--------|------|
| `ok` | Presensi berhasil |
| `skipped` | Sudah presensi sebelumnya (tidak diproses ulang) |
| `error` | Gagal — lihat kolom `detail` atau log di Actions |

---

## 6. Menjalankan di Komputer Sendiri (Opsional)

Perlu [Go 1.24+](https://go.dev/dl/) terpasang:

```bash
make kkn      # presensi semua akun, langsung
make cron     # mode sama dengan GitHub Actions (tunggu acak antar desa)
make logbook  # logbook saja
make all      # presensi + logbook
```

Perintah `cron` juga bisa dispesifikkan, misalnya `go run ./cmd/presensi cron logbook`.

> Catatan: saat login SSO kadang diminta captcha. Solver captcha otomatis sudah tersedia di GitHub Actions; kalau jalan di komputer sendiri biasanya tidak ada berkas ONNX-nya, jadi untuk hasil paling stabil gunakan GitHub Actions saja.

---

## 7. Keamanan

- **Jangan** menaruh password asli di `config.yaml` pada repo publik — gunakan secret `CONFIG_YAML` (Cara B di atas).
- Workflow terjadwal otomatis dimatikan GitHub setelah **60 hari** repo tidak aktif. Jika terjadi, buka tab **Actions**, pilih workflow **presensi**, lalu klik **Enable workflow** untuk mengaktifkannya lagi.

---

## 8. Masalah Umum

| Gejala | Kemungkinan penyebab & solusi |
|--------|-------------------------------|
| Run harian hijau tapi tidak ada presensi | Masih `dry_run: true`, atau akun belum diisi (masih akun contoh) |
| Run terjadwal selalu *skipped* | `PRESENSI_ENABLED` belum `true` — lihat bagian 1b |
| `status: error` dengan `oauth: ...` | Username/password salah atau kendala SSO — cek log di tab Actions |
| Workflow tidak jalan sama sekali | Kemungkinan di-disable karena 60 hari tidak aktif — aktifkan lagi lewat tab Actions |
| Run berhenti di tengah jalan | Job melebihi batas 6 jam GitHub — perkecil `village_wait_max` atau kurangi jumlah desa |
