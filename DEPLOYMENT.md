# Panduan Deployment YANZ DIGITAL COMMERCE DASHBOARD (YDCD) ke VPS

Dokumen ini menjelaskan cara men-deploy aplikasi YDCD (Frontend React + Vite) ke VPS Linux (contoh: Ubuntu 20.04/22.04) menggunakan Nginx sebagai web server.

Karena aplikasi ini menggunakan **Supabase** sebagai backend, VPS hanya bertugas men-serve file statis frontend.

## Prasyarat

1.  **VPS** dengan OS Linux (Ubuntu 22.04 LTS direkomendasikan).
2.  **Domain** yang sudah diarahkan ke IP VPS (A Record).
3.  Akses **SSH** ke VPS.

---

## Langkah 1: Update Server & Install Tools

Login ke VPS via SSH dan jalankan perintah berikut untuk mengupdate sistem dan menginstall tools dasar.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install git curl nginx -y
```

## Langkah 2: Install Node.js

Kita perlu Node.js untuk melakukan proses `build` aplikasi. Kita akan menggunakan NVM (Node Version Manager) atau menginstall langsung dari NodeSource. Berikut cara install Node.js 18 LTS:

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verifikasi instalasi
node -v
npm -v
```

## Langkah 3: Clone Repository & Build Aplikasi

1.  Clone kode sumber aplikasi ke folder `/var/www/ydcd` (atau folder home user Anda, lalu dipindahkan).

    ```bash
    cd /var/www
    sudo mkdir ydcd
    sudo chown -R $USER:$USER ydcd
    cd ydcd
    
    # Ganti URL_REPO dengan URL git repository Anda
    git clone https://github.com/username/repo-name.git .
    ```

2.  Install dependencies dan build.

    ```bash
    npm install
    
    # Buat file .env jika belum ada (sesuaikan dengan config Supabase Anda)
    # nano .env
    # Isi dengan:
    # VITE_SUPABASE_URL=https://xyz.supabase.co
    # VITE_SUPABASE_ANON_KEY=eyJh...
    
    npm run build
    ```

    Setelah proses ini, akan muncul folder `dist`. Folder inilah yang berisi aplikasi siap pakai.

## Langkah 4: Konfigurasi Nginx

Kita perlu mengkonfigurasi Nginx agar men-serve folder `dist` dan menangani routing React (SPA).

1.  Buat file konfigurasi baru di `/etc/nginx/sites-available/ydcd`.

    ```bash
    sudo nano /etc/nginx/sites-available/ydcd
    ```

2.  Isi dengan konfigurasi berikut (ganti `domain-anda.com` dengan domain asli):

    ```nginx
    server {
        listen 80;
        server_name domain-anda.com www.domain-anda.com;

        root /var/www/ydcd/dist;
        index index.html;

        # Gzip Compression untuk performa lebih cepat
        gzip on;
        gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

        location / {
            # Penting untuk SPA: jika file tidak ditemukan, arahkan ke index.html
            try_files $uri $uri/ /index.html;
        }

        # Cache untuk aset statis
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, no-transform";
        }
    }
    ```

3.  Aktifkan konfigurasi dengan membuat symlink.

    ```bash
    sudo ln -s /etc/nginx/sites-available/ydcd /etc/nginx/sites-enabled/
    ```

4.  Test konfigurasi dan restart Nginx.

    ```bash
    sudo nginx -t
    sudo systemctl restart nginx
    ```

Sekarang web Anda sudah bisa diakses via HTTP (`http://domain-anda.com`).

## Langkah 5: Setup SSL (HTTPS) dengan Certbot

Agar aman (dan wajib untuk fitur browser modern tertentu), pasang SSL gratis dari Let's Encrypt.

1.  Install Certbot dan plugin Nginx.

    ```bash
    sudo apt install certbot python3-certbot-nginx -y
    ```

2.  Jalankan Certbot.

    ```bash
    sudo certbot --nginx -d domain-anda.com -d www.domain-anda.com
    ```

    Ikuti instruksi di layar (masukkan email, setujui TOS). Certbot akan otomatis mengupdate konfigurasi Nginx Anda untuk menggunakan HTTPS.

## Langkah 6: Update Aplikasi di Masa Depan

Jika ada update kode, langkah yang perlu dilakukan di VPS:

```bash
cd /var/www/ydcd
git pull origin main
npm install # jika ada update package
npm run build
# Tidak perlu restart Nginx kecuali mengubah config Nginx
```

---

**Selesai!** Aplikasi YDCD Anda sekarang live di VPS.
