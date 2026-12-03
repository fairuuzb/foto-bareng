# foto-bareng

4 pose, 1 lagu, 2 hati. Photobooth online buat foto bareng berdua dari tempat yang beda.

Cara pakai:

1. Buka website-nya, tekan Mulai, izinkan kamera.
2. Kirim link undangan ke pasangan (tombol Salin link atau Kirim via WhatsApp).
3. Pasangan buka link, tekan Gabung, izinkan kamera.
4. Tekan Mulai foto. Lagu Flowers jalan, tiap pose ada arahan gaya, terus countdown 3-2-1 di dua layar.
5. Tulis caption, terus tekan Simpan strip.

Teknis: `index.html` + `song.mp3`. Kamera lewat getUserMedia, koneksi berdua lewat PeerJS (WebRTC), lagu diputar dari file sendiri biar barengan di dua HP.
