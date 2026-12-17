# Water Quality Monitoring System

Dashboard web untuk memantau kualitas air Danau Toba, Sumatera Utara, berdasarkan data sensor dari buoy (pelampung).

![Tampilan dashboard Water Quality Monitoring System](public/dashboard.jpeg)

## Fitur

- **Data real-time:** oksigen terlarut (DO), pH, total padatan terlarut (TDS), kekeruhan, dan suhu air, masing-masing dengan indikator status.
- **Grafik riwayat:** perubahan setiap parameter dari waktu ke waktu.
- **Unduh laporan:** PDF (mingguan, bulanan, tahunan), Excel (.xlsx), dan CSV.
- **Lokasi perangkat:** posisi buoy pada peta (Leaflet dan OpenStreetMap).
- **Status LoRa:** RSSI, SNR, dan packet loss.
- **Peringatan data:** pemberitahuan saat tidak ada data baru dari buoy.
- **Dua bahasa (EN/ID)** dan **mode gelap**.

## Teknologi

- [Next.js](https://nextjs.org)
- [Leaflet](https://leafletjs.com) dan [OpenStreetMap](https://www.openstreetmap.org)
- LoRa untuk komunikasi perangkat

## Menjalankan di Komputer Lokal

Pastikan Node.js (versi LTS) dan Git sudah terpasang.

```bash
git clone https://github.com/rekadina/monitoring-air-danau.git
cd monitoring-air-danau
npm install
npm run dev
```

Buka http://localhost:3000 di browser.