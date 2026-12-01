# Birds Swarm Simulation: Murmuration Burung Jalak (NetLogo ABM)

Ini adalah model berbasis agen (*Agent-Based Model*) untuk **murmuration burung jalak**, yaitu ribuan burung yang terbang sebagai satu gumpalan yang terus berubah bentuk, terpecah, lalu bergabung lagi. Setiap burung hanya mengikuti tiga aturan lokal boids (separation, alignment, cohesion). Model ini bisa membandingkan dua cara burung memilih tetangga:

- **metric**: burung memperhatikan semua burung lain dalam radius `vision`.
- **topological**: burung hanya memperhatikan `k-neighbors` tetangga terdekat. Ballerini et al. (2008) menemukan bahwa jalak memperhatikan sekitar 6–7 tetangga terdekat.

## 1. Instalasi
1. Unduh **NetLogo** (gratis) dari https://ccl.northwestern.edu/netlogo/download.shtml. Mirror: https://downloads.netlogo.org. Di Windows, NetLogo juga bisa dipasang dengan `winget install CCL.NetLogo`.

## 2. Menjalankan model
1. Buka `birds-swarm.nlogo` lewat **File → Open**.
2. Tekan **setup**, lalu **go**.
3. Ubah slider saat simulasi berjalan untuk melihat efeknya.

| Parameter | Arti | Default |
|---|---|---|
| `population` | Jumlah burung | 400 |
| `neighbor-mode` | Cara memilih tetangga: `metric` atau `topological` | topological |
| `k-neighbors` | Jumlah tetangga (mode topological) | 7 |
| `vision` | Radius pandang (mode metric) | 5 |
| `max-perception` | Batas jarak pandang pada mode topological | 10 |
| `minimum-separation` | Jarak minimum sebelum burung menghindar | 1 |
| `max-align-turn` / `max-cohere-turn` / `max-separate-turn` | Sudut belok maksimum per tick untuk tiap aturan | 5 / 3 / 1.5 |
| `noise` | Simpangan baku gangguan arah (derajat) | 2 |
| `base-speed` | Kecepatan rata-rata (patch/tick) | 0.8 |
| `boundary-mode` | Perilaku di tepi dunia: `wrap` (keluar di satu sisi, masuk dari sisi seberang) atau `bounce` (memantul di dinding). Eksperimen BehaviorSpace memakai `wrap`. | bounce |
| `cluster-radius` | Ambang jarak dua burung dianggap satu kluster | 3 |
| `warmup-ticks` | Tick awal yang tidak dihitung dalam rata-rata `mean-*` | 1000 |
| `color-by-cluster?` | Mewarnai kluster selain kluster terbesar | off |

### Metrik
- **Polarisasi**: 0 berarti arah burung acak, 1 berarti semua burung terbang searah.
- **NND**: rata-rata jarak ke tetangga terdekat, sebagai ukuran kerapatan kawanan.
- **Jumlah kluster** dan **fraksi kluster terbesar**: mengukur kawanan yang terpecah atau bergabung.
- **Rg**: radius girasi kluster terbesar, sebagai ukuran sebaran kawanan.
- **Nilai `mean-*`**: rata-rata setiap metrik setelah `warmup-ticks`. Nilai ini yang dicatat oleh BehaviorSpace.

## 3. Eksperimen (BehaviorSpace)
Buka **Tools → BehaviorSpace**, pilih salah satu eksperimen, lalu klik **Run**. Pilih *Table output* dan simpan hasilnya di folder `results/`.

| Eksperimen | Variasi | Jumlah run | Pertanyaan |
|---|---|---|---|
| `uji-cepat` | metric vs topological × wrap vs bounce, 300 tick | 4 | Apakah model berjalan dengan benar? |
| `noise-sweep` | noise 0–30 × 2 mode × 10 ulangan | 320 | Bagaimana transisi fase dari keadaan teratur ke acak? |
| `density-robustness` | populasi 100–1000 × 2 mode × 10 ulangan | 100 | Apakah interaksi topologis lebih tahan terhadap perubahan kerapatan? |
| `k-sweep` | k 1–15 × 10 ulangan | 150 | Berapa nilai k minimum agar kawanan tetap kohesif? |

## Referensi
- Reynolds (1987), *Flocks, herds and schools: A distributed behavioral model*.
- Ballerini et al. (2008), *Interaction ruling animal collective behavior depends on topological rather than metric distance*, PNAS.
- Vicsek et al. (1995), *Novel type of phase transition in a system of self-driven particles*, PRL.
- Wilensky (1998), NetLogo Flocking model.
