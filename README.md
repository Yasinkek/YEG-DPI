# YEG DPI v3.0 🛡️

Android için DPI (Deep Packet Inspection) tabanlı site engellerini aşan, Wi-Fi ve mobil veride çalışan uygulama. Motor tamamen bu projede yazılmıştır.

[![İNDİR](https://img.shields.io/badge/İNDİR-YEG--DPI.apk-brightgreen?style=for-the-badge)](../../releases/latest)

> Trafiği dışarıdaki bir sunucuya göndermez. Her şey telefonda olur.

## Nasıl çalışır
- Telefonda yerel bir VPN arayüzü (VpnService) açılır, tüm IPv4 trafiği yakalanır.
- TCP bağlantıları uygulamanın kendi yığınında işlenir.
- TLS ClientHello paketi SNI'ın ortasından ikiye bölünüp ayrı gönderilir, DPI siteyi tanıyamaz.
- DNS sorguları DoH (şifreli) ile gider, DNS engeline karşı.
- QUIC (UDP) engellenir, tarayıcılar TCP'ye döner.

## Kurulum
1. [Releases](../../releases/latest) sayfasından `YEG-DPI.apk` indir, kur.
2. Uygulamayı aç, **BAŞLAT** bas, VPN iznini onayla.

## Yenilikler (v3.0)
- Kendi yazdığımız motor
- Yeni ad ve simge
- DoH ile şifreli DNS
- SHA-256 doğrulama kodu

## Bilinen sınırlar
- Sadece IPv4. IPv6 devre dışı bırakılır.
- Operatöre göre bölme noktası/süresi ayarı gerekebilir.
