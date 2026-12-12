# Akıllı gözlük kasası (ekransız, ses + mikrofon)

Kalın asetat tarzı çerçeve. Sağ sapta elektronik, sol sapta pil var. Kapaklar tırnaklı, bastırınca "tık" diye oturuyor.

| Dosya | Ne | Baskı yönü |
|---|---|---|
| `stl/cerceve.stl` | Ön çerçeve + menteşe + burun pedleri | Ön yüz tablaya |
| `stl/sag_sap.stl` / `stl/sag_kapak.stl` | Super Mini, TTP223, INMP441, PAM8302, hoparlör | Dış yüz tablaya |
| `stl/sol_sap.stl` / `stl/sol_kapak.stl` | 250mAh LiPo, TP4056, anahtar, USB-C şarj deliği, dışta "remı" logosu | Dış yüz tablaya |
| `stl/remi_nokta.stl` | Logodaki ı'nın kırmızı noktası (küçük disk) | Düz |

Hiçbir parça destek istemiyor. PLA ya da PETG, 0.2mm katman, %20 doluluk kullan.

## Montaj
- **Menteşe pimi:** 1.75mm filament parçası. Taktıktan sonra uçlarını havyayla hafifçe ezip erit.
- **Kablolar:** Sol saptan iki kablo (OUT+ anahtardan sonra, GND) menteşenin yanındaki delikten çıkar, çerçevenin arkasındaki üst kanaldan karşıya geçer. Kanala bir damla yapıştırıcı sür. Menteşede biraz boşluk bırak, katlanırken kablo esnesin.
- **Mikrofon (INMP441):** Sesi PCB'nin altındaki delikten alıyor. O yüzü sapın dış duvarına, mikrofon deliğinin tam üstüne yapıştır ve etrafını sıcak silikonla kapat.
- **TTP223:** Ped tarafını dış duvardaki yuvarlak çukurun arkasına yapıştır. Super Mini onun üstüne oturur.
- **Hoparlör:** Kapağın ızgarasının arkasına sıcak silikonla yapıştır, arkasına küçük bir sünger koy.
- **Kod yüklemek için** sağ kapağı açıp Super Mini'nin USB-C'sine takman gerekiyor (ya da ileride kablosuz OTA ile).

## Remi logosu
Sol sapın dış yüzünde "remı" yazısı 0.6mm derinliğinde oyulu, ı'nın üstünde 0.9mm'lik bir cep var.
`remi_nokta.stl` parçasını **kırmızı** filamentle bas ve cebe bir damla yapıştırıcıyla bastır.
İstersen yazının içini beyaz ya da gümüş boya kalemiyle doldurup fazlasını sil.

## Ölçü ayarı
Parçalar gelince kumpasla ölç, `gozluk.scad` dosyasının başındaki ölçüleri düzelt
(`mc`, `pam`, `spk`, `bat`, `tp`, ...). Çerçeve için `lensW`, `lensH`, `bridge`, sap açısı için `splay` değişkenleri var.

STL çıkarmak için (`sol_sap` ve `sol_kapak` dosyada zaten aynalanmış, ayrıca aynalama):
`openscad -D 'part="cerceve"' -o cerceve.stl gozluk.scad`
