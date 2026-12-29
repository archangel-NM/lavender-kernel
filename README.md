# Archangel kernel — lavender

Kernel Redmi Note 7 (lavender, SDM660, 4.19) untuk Android 13, basis SouthWest-NG 0.25.1 + BakaSU, dikemas AnyKernel3. Build dijalankan manual lewat GitHub Actions (`workflow_dispatch`).

## Varian terkini: Archangel Perf

- Versi kernel: `4.19.325-Archangel-Perf`
- Perangkat: **hanya Redmi Note 7 (lavender)**
- ROM: **hanya ArrowOS 13.1**
- Root: **BakaSU sudah termasuk** di dalam kernel
- Paket install: zip kernel AnyKernel3, di-flash lewat recovery

> **Peringatan:** Jangan flash kernel ini di perangkat atau ROM lain. Selalu **backup partisi boot** sebelum flash, dan simpan backup itu di tempat yang bisa diakses dari recovery. Flash kernel selalu berisiko bootloop; risiko ditanggung sendiri.

## Changelog

Perubahan dibangun bertahap dari varian performance sebelumnya sampai menjadi Archangel Perf:

| Tahap | Perubahan |
| --- | --- |
| Perf1 | ZRAM dedup diaktifkan; TCP BBR + qdisc `fq` sebagai default. |
| Perf2-iocost | `blk-iocost` diaktifkan; I/O scheduler `mq-deadline`. |
| C24EXP | Toolchain Neutron Clang 24; Full LTO; optimasi Polly. |
| DAMONEXP | Backport `DAMON_RECLAIM`. |
| HZ250EXP | Timer frequency dinaikkan ke HZ 250. |
| PLANTEDEXP | DAMON dan MGLRU `min_ttl` 1000 ditanam (baked-in) sebagai bawaan kernel. |
| Archangel Perf | KCAL ditambahkan; menjadi varian terkini `4.19.325-Archangel-Perf`. |

## Fitur tertanam (baked-in)

Fitur berikut tertanam sebagai bawaan Archangel Perf, tanpa perlu modul atau script tambahan:

- Root BakaSU termasuk di dalam kernel.
- ZRAM dedup.
- TCP congestion control BBR dengan qdisc `fq`.
- `blk-iocost` dan I/O scheduler `mq-deadline`.
- DAMON dengan `DAMON_RECLAIM` (backport), ditanam sebagai bawaan.
- MGLRU dengan `min_ttl` 1000, ditanam sebagai bawaan.
- Timer frequency HZ 250.
- KCAL untuk penyesuaian warna layar.
- Dibangun dengan Neutron Clang 24, Full LTO, dan Polly.

## Cara install lewat recovery

1. Pastikan perangkat adalah Redmi Note 7 (lavender) dan ROM yang terpasang ArrowOS 13.1.
2. **Backup partisi boot** di recovery sebelum melakukan apa pun.
3. Salin zip kernel Archangel Perf ke penyimpanan perangkat.
4. Boot ke recovery, lalu flash zip kernel Archangel Perf.
5. Reboot ke sistem.
6. Verifikasi versi kernel dan fitur seperti di bawah.

## Verifikasi di perangkat

Jalankan di terminal (sebagai root bila perlu) setelah boot:

```sh
uname -r
# diharapkan: 4.19.325-Archangel-Perf

cat /proc/version
# memeriksa toolchain yang dipakai membangun kernel (Neutron Clang 24)

zcat /proc/config.gz | grep -E 'CONFIG_HZ=|CONFIG_DAMON|CONFIG_LRU_GEN|CONFIG_TCP_CONG_BBR|CONFIG_NET_SCH_FQ|CONFIG_ZRAM'
# HZ 250, DAMON/DAMON_RECLAIM, MGLRU, BBR, fq, dan ZRAM aktif

cat /proc/sys/net/ipv4/tcp_congestion_control
# diharapkan: bbr

cat /proc/sys/net/core/default_qdisc
# diharapkan: fq

cat /sys/kernel/mm/lru_gen/min_ttl_ms
# diharapkan: 1000

cat /sys/block/zram0/comp_algorithm
cat /sys/block/zram0/mm_stat
# ZRAM aktif; kolom dedup pada mm_stat menunjukkan deduplikasi berjalan

cat /sys/block/mmcblk0/queue/scheduler
# mq-deadline terpilih (ditandai kurung siku)
```

Untuk KCAL, periksa node KCAL di `/sys` (misalnya di bawah platform `kcal_ctrl`) dan pastikan nilai RGB bisa dibaca/diubah lewat aplikasi pengatur kernel yang mendukung KCAL. Untuk BakaSU, buka aplikasi manajer BakaSU dan pastikan status root terdeteksi aktif.

## Rollback

Bila terjadi bootloop atau masalah lain:

1. Boot ke recovery.
2. Restore backup partisi boot yang dibuat sebelum flash, **atau** flash kembali zip kernel varian stabil sebelumnya.
3. Reboot ke sistem dan pastikan perangkat boot normal.

## Varian sebelumnya

| Varian | Workflow | Artifact |
| --- | --- | --- |
| Stabil | `build-a13-bakasu.yml` | `Archangel-lavender-a13-bakasu.zip` |
| Performance v1 | `build-a13-bakasu-performance.yml` | `Archangel-lavender-a13-bakasu-performance-v1.zip` |

Varian stabil tidak diubah oleh varian performance. Keduanya memakai source, patch BakaSU, toolchain, dan AnyKernel3 yang sama persis; performance v1 hanya menambah satu config fragment (`configs/archangel-performance.config`) dan nama versi berbeda (`-Archangel-A13-Perf1`).

### Performance v1

Targetnya bukan menaikkan clock atau voltase, melainkan mengurangi kerja dan stall yang tidak perlu pada beban campuran: multitasking, scroll, membuka aplikasi, dan tekanan memori. Setiap perubahan harus bisa diverifikasi di perangkat dan bisa di-rollback dengan flash varian stabil.

| Perubahan | Alasan | Verifikasi |
| --- | --- | --- |
| ZRAM dedup | Menghemat RAM pada halaman identik di ZRAM; mengurangi tekanan memori dan reclaim. | `CONFIG_ZRAM_DEDUP=y`; `/sys/block/zram0/mm_stat` menampilkan kolom dedup. |
| BBR + fq | Throughput dan latensi jaringan lebih baik di link yang lossy; fq adalah pasangan qdisc yang dianjurkan untuk BBR. | `tcp_congestion_control=bbr`; `default_qdisc=fq`. |

Tidak diubah: governor, frekuensi/voltase CPU-GPU, thermal, scheduler CPU, I/O scheduler, dan swappiness. Pengujian A/B memakai ROM, aplikasi, dan skenario yang sama antara stabil dan performance v1.

Rollback performance v1: flash kembali zip varian stabil atau restore backup partisi boot. Selalu backup boot sebelum flash kernel apa pun.
