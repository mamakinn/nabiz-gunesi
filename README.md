# Nabız Güneşi

Kerem'in kişisel sağlık uygulaması. Telefonda ana ekrana eklenen bir web uygulaması (PWA).

- **Veri:** Garmin Personal API → Supabase (`garmin-sync` fonksiyonu, saatte bir).
- **Giriş:** Supabase hesabı (e-posta + şifre). Veriyi satır düzeyinde güvenlik (RLS) korur; bu depoda sağlık verisi yok.
- **Yemek, su, kilo:** Uygulamadan girilir, Supabase'e yazılır.

Dosyalar: `index.html` (uygulamanın tamamı), `sw.js` (çevrimdışı kabuk), `manifest.webmanifest`, simgeler.
