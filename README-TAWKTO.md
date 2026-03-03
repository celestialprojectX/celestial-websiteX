# Panduan Konfigurasi Tawk.to Live Chat

## Langkah-langkah Mengaktifkan Tawk.to Live Chat

### 1. Login ke Dashboard Tawk.to
- Buka https://dashboard.tawk.to
- Login dengan akun Anda:
  - Email: celestialtravlers@gmail.com
  - Password: #Mantapuu7

### 2. Dapatkan Property ID
1. Setelah login, klik menu **"Administration"** (ikon roda gigi) di sidebar kiri
2. Klik **"Chat Widget"**
3. Copy **Property ID** Anda (format: `5xxxxxxxx` atau `6xxxxxxxx`)

### 3. Update File HTML
Ganti `YOUR_PROPERTY_ID` di semua file HTML dengan Property ID Anda:

**File yang perlu diupdate:**
- index.html
- about.html
- service.html
- destination.html
- booking.html
- blog.html
- contact.html

**Cari kode ini di setiap file:**
```javascript
s1.src='https://embed.tawk.to/YOUR_PROPERTY_ID/default';
```

**Ganti menjadi:**
```javascript
s1.src='https://embed.tawk.to/PROPERTY_ID_ANDA/default';
```

Contoh:
```javascript
s1.src='https://embed.tawk.to/5f1234567890abcdef123456/default';
```

### 4. Verifikasi
- Buka website Anda di browser
- Widget chat Tawk.to akan muncul di pojok kanan bawah
- Test dengan mengirim pesan dari widget chat

### 5. Kustomisasi Widget (Opsional)
Anda bisa mengkustomisasi tampilan widget chat melalui dashboard Tawk.to:
- Warna widget
- Pesan sambutan
- Posisi widget
- Jam operasional
- Dan banyak lagi

## Catatan Penting
- Widget chat akan aktif 24/7 sesuai pengaturan di dashboard Tawk.to
- Pastikan Anda atau tim customer service selalu siap merespon
- Anda bisa mengatur auto-reply dan offline message di dashboard

## Fitur Tawk.to yang Tersedia
- **Live Chat**: Chat real-time dengan pengunjung website
- **Monitoring**: Lihat pengunjung yang sedang online
- **History**: Riwayat percakapan tersimpan
- **Mobile App**: Tersedia aplikasi Android & iOS
- **Multi-agent**: Bisa ditangani oleh beberapa admin/agent
- **File Sharing**: Bisa kirim file dan gambar
- **Pre-chat Form**: Form data diri sebelum chat

## Butuh Bantuan?
- Dokumentasi: https://www.tawk.to/knowledgebase/
- Support: support@tawk.to
