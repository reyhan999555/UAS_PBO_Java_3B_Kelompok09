# Database

| File | Keterangan |
|---|---|
| `db_fitzone.sql` | **Import file ini saja.** Membuat database `db_fitzone`, 7 tabel, dan data dummy untuk pengujian. |
| `MIGRASI_NONAKTIF_ANGGOTA.sql` | Riwayat perubahan skema (status NONAKTIF). Sudah termasuk di `db_fitzone.sql`. |
| `FIX_PEMBAYARAN_MIGRATION.sql` | Riwayat perubahan skema (harga REGULAR/VIP). Sudah termasuk di `db_fitzone.sql`. |

Cara import: buka phpMyAdmin → tab **Import** → pilih `db_fitzone.sql` → **Go**.
