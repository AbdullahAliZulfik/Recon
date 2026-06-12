# Kopi Senja CTF Web

Website kedai kopi sederhana (HTML/CSS/JS, disajikan via Nginx) dengan 3 flag tersembunyi untuk latihan recon.

## Deploy

```bash
docker compose up -d --build
```

Akses di `http://localhost:8080`

## Flag Locations (untuk referensi)

1. **kaliber{Recon_Whois_Pemula}** — komentar HTML di `<head>` index.html (gaya catatan registrasi domain), ditemukan dengan `curl`/`view-source`, bisa dianalogikan sebagai data WHOIS untuk asset ini.
2. **kaliber{Whatweb_Header_Hunter}** — custom header `X-Powered-By`, terdeteksi via:
   ```bash
   whatweb http://localhost:8080
   nmap -sV --script http-headers localhost -p 8080
   ```
3. **kaliber{Info_Janda}** — file backup tersembunyi di `/backup/config.bak`, terdeteksi via:
   ```bash
   nikto -h http://localhost:8080
   nuclei -u http://localhost:8080 -t exposures/
   ```
   atau langsung `curl http://localhost:8080/backup/config.bak`

## Catatan

Untuk skenario WHOIS yang lebih realistis, flag 1 sebaiknya ditempatkan di registrasi domain asli saat deploy publik (misalnya field "Registrant Organization" di WHOIS record domain yang dipakai), karena WHOIS murni tidak bisa dibaca dari konten web statis.