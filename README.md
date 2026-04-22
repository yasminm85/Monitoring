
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

### Daftar Yang Belum Dikerjakan
- Diagram ASCII (waktu yang tidak mencukupi)
