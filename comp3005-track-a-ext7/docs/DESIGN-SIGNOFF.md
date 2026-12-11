# Extension 7 · Lab görüşmesi

Bu sayfa ekip içi çalışma taslağıdır. Onaylanan kararları ve tarihlerini ekip doldurur.

| Hocaya sorulacak soru | Karar veya kaynak |
|---|---|
| Extension 7'de iki komut da zorunlu mu? Önerilen mnemonic'ler `POPCNT rd, rs` ve `CLZ rd, rs`. | |
| Base ISA için resmî encoding tablosu veya başlangıç `isa.json` dosyası var mı? Özellikle I-formatında `0001` altında listelenen komutları ayıran bitler hangileri? | |
| Extension hangi boş encoding alanını kullanabilir? Kullanılmayan operand bitleri için ayrılmış değer veya illegal trap bekleniyor mu? | |
| `Z` ve `C` için base kuralları neler? Extension mevcut bayrakları nasıl etkileyebilir? | |
| Track A'nın yavaş örneğinde aynı çıktıyı veren farklı algoritmalar kabul ediliyor mu? Karşılaştırmada hangi başlangıç durumu ve ölçüm sınırları bekleniyor? | |

## Elle doğrulanacak sonuçlar

İki komutun da kabul edildiği varsayımıyla, 16 bitlik tek kaynak operand için başlangıç örnekleri:

| Kaynak | POPCNT | CLZ | Amaç |
|---|---:|---:|---|
| `0x0000` | 0 | 16 | Sıfır girdisi |
| `0x8000` | 1 | 0 | En yüksek bit |
| `0x0001` | 1 | 15 | En düşük bit |
| `0xFFFF` | 16 | 0 | Tam dolu girdi |
| `0x00F0` | 4 | 8 | İlk birden sonraki sıfırların etkisi |

Bu değerler aday beklenen sonuçlardır. Logisim testleri çalıştırılınca ayrı kaydedilir. İmzadan sonra arka arkaya extension kullanımı, `$0` hedefi, `rd = rs` ve yakın encoding'ler için test ekleyin.

## Track A ölçüm taslağı

Aday program bir doluluk maskesi için dolu yuva sayısını ve en yüksek dolu yuvayı hesaplar. Sıfır maskede yuva bulunmadığını ayrıca bildirir. Base ve extension sürümlerinde aynı girdiyi, başlangıç durumunu, çıktıyı ve ölçüm sınırlarını kullanın. Workbench'te extension kapalıyken base sürümünü, açıkken extension sürümünü çalıştırmayı planlayın. Kart sayaçlarıyla çevrim ve emekli komut sayısını kontrol edin. Yavaş örneği önce deneyle doğrulayın.
