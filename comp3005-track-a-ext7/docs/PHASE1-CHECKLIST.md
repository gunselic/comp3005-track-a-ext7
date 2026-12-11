# Faz 1 kontrol listesi

## Kayıt ve kart · 11 Aralık, 17.00

- [ ] İki ekip üyesi, Track A ve Extension 7 sınıf listesinde kayıtlı.
- [ ] Repo bağlantısı sınıf listesinde ve hocanın repo erişimi doğrulandı.
- [ ] Kartın stok durumuyla ilgili hocaya bilgi verildi ve teslim alma planı netleştirildi.
- [ ] Kart teslim alındığında gerçek kart kimliği README'ye işlendi.

## Lab onayı · 14–18 Aralık

- [ ] Ekip veri yolu, kontrol FSM/decoder, bellek haritası ve Workbench pencere taslağını el çizimi olarak hazırladı.
- [ ] LUT4, DFF ve BSRAM tahminleri el çizimlerine yazıldı.
- [ ] Resmî base ISA kodlamaları ve Extension 7 kapsamı hocayla netleştirildi.
- [ ] Çizimler tarihli ve hoca tarafından paraflı. Taramalar rapor ekine eklendi ve orijinaller saklandı.
- [ ] Logisim çekirdeği ile işlemci kodu çalışması tasarım onayından sonra başladı.

## Teslim · 21 Aralık, 23.59

| Puan | Ölçüt | Kontrol edilecek kanıt |
|---:|---|---|
| 20 | Şartname ve encoding | Base ve extension'ı kapsayan `isa.json` v1, tam encoding tablosu, geçersiz encoding davranışı |
| 20 | Veri yolu ve kontrol | Tarihli ve paraflı çizimler, bellek haritası, extension'ın çevrim bazında zamanlaması |
| 20 | Logisim | Tek çevrimli çekirdek, ekip yapımı ALU, görünür register mux ve decoder, yasa dışı opcode trap çıkışı, en az 15 otomatik vektör, extension logic cone ve doğruluk tablosu, sınırlamalar paragrafı, kırmızı kablosuz devre |
| 15 | Yazılım ve donanım planı | Assembler planı, ortak trace formatı, Workbench çekirdek/UI ayrımı ve pencere ekran görüntüsü, RTL modül planı |
| 10 | Kart bring-up | Flash'tan LED blink, button read ve 7-segment multiplexing, yorumlu `.cst`, sentez raporu, kısa video |
| 10 | Tahminler ve test planı | LUT4/DFF/BSRAM/fmax tahminleri, extension çevrim tahminleri, katalog → Logisim vektörü → `tests.yaml` eşlemesi |
| 5 | Dokümantasyon ve süreç | Ek E sırasındaki PDF, okunabilir şekiller, gerçek commit geçmişi, AI beyanı |

- [ ] Tasarım PDF'si ekler hariç en fazla 15 sayfa.
- [ ] `phase1` etiketi doğru commit'i gösteriyor ve ders sayfasına PDF yüklendi.
- [ ] PDF ile repo referansları aynı sürüme işaret ediyor.

Tüm saatler Türkiye saatidir. Rubrik ve teslim şartları için proje yönergesinin 8–9 ve 15–18. sayfalarına bakın.
