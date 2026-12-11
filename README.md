# 0x94 DISC WRITER — v0.2 Offline Edition

Windows 10/11 için Türkçe CD/DVD veri diski yazdırma prototipi. IMAPI 2.0 ve .NET Framework 4.x kullanır. İnternet veya lisans anahtarı gerekmez.

## Derleme
`BUILD.bat` çalıştırın veya Actions sekmesindeki başarılı Windows Build çıktısını indirin.

## v0.2
Boş medya ve kapasite kontrolleri, hata kodları, geçici alan kontrolü, zorunlu SHA-256 dosya doğrulaması. Yazma sonrasında aynı diski fiziksel olarak yeniden takın ve doğrulama tamamlanana kadar bekleyin. IMAPI yerleşik doğrulaması kullanılmaz; dosya bazlı doğrulama uygulanır. Yazma ile doğrulama sonuçları ayrı raporlanır.

## Sınırlamalar
Yalnızca fiziksel olarak boş ve desteklenen diskler; disk sonlandırılır. ISO, disk silme ve hız seçimi henüz yok. Geçici çalışma alanına dosya kopyalanır; normal silme güvenli imha değildir. Fiziksel yazdırma testi tamamlanmadı. Önce önemsiz dosyalarla test edin; kurum verileri için yetkili onay alın. Bu araç sertifikalı adli bilişim yazılımı değildir.
