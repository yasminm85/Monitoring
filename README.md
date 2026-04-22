
# Monitoring K24

### Gambaran Singkat
Sistem monitoring menggunakan Prometheus untuk melakukan penarikan data, cAdvisor memantau  ke dalam container. Node exporter memantau host cpu, ram, disk. Kemudian alertmanager berfungsi sebagai alarm jika ada kondisi tertentu yang mengharuskan mengirim notifikasi

### Prasyarat
Versi docker: Docker version 29.4.0. 

Os: macOS (M1)

### Setup
- Clone Repo
```bash
git clone https://github.com/yasminm85/Monitoring.git
cd Monitoring
```
- Jalankan Docker Compose
```bash
docker-compose up -d
```
- Cek status pastikan semuanya Up
```bash
docker ps
```
- Akses Grafana
```bash
http://localhost:3000
```
masukkan username `admin` dan password `k24monitoring2026`

### Url
| Service | URL | Default Credentials |
| :--- | :--- | :--- |
| **Prometheus** | [http://localhost:9090](http:/localhost:9090) | No Auth |
| **Grafana** | [http://localhost:3000](http://localhost:3000) | `admin` / `k24monitoring2026` |
| **cAdvisor** | [http://localhost:8080](http://localhost:8080) | No Auth |
| **Alertmanager** | [http://localhost:9093](http://localhost:9093) | No Auth |

### Penjelasan pada rules
- Disk kenapa dibuat 20% kalau dibawah itu nanti performanya drop nanti os tidak bisa diberikan waktu untuk ruang kosong update
- CPU pakenya 2m karena menghindari spike dan juga beda dengan disk karakternya

### PromQL
```bash
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80
```
`100 - ( ... * 100)` buat dapatin nilai usage 
`node_cpu_seconds_total{mode="idle"}` ambil data saat CPU tidak melakukan apa-apa
`avg by (instance)` rata-rata core
`80` threshold 
```bash
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[1m])) * 100) > 95
```
sama ajah cuma bedanya ada di rentang waktu terkahir cuma 1 menit dan threshold `90`
```bash
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes > 0.95
```
`node_memory_MemTotal_bytes` total kapasitas memory 
`node_memory_MemAvailable_bytes` memory yang tersedia
```bash
node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}
```
`node_filesystem_avail_bytes` jumlah kapasitas disk yang kosong
`node_filesystem_size_bytes` kapasitas total disk
```bash
up == 0
```
untuk healtcheck up dan down
```bash
rate(container_cpu_usage_seconds_total[5m])
```
`container_cpu_usage_seconds` mencatat berapa detik CPU digunakan oleh setiap container
`5m` 5 menit terkahir
`rate()` hitung kecepatan pemakaian 


### Daftar Yang Belum Dikerjakan
- Diagram ASCII (waktu yang tidak mencukupi)
