# Değişiklik Günlüğü

## 2027-01-02
- README.txt içindeki kullanım adımlarına ampul (ipucu) butonunun ne işe yaradığı eklendi ve dosyanın sonundaki geçmiş değişiklik maddelerinin üstüne "Sürüm notları:" başlığı konuldu; kod değişmedi.

## 2027-01-01
- script.js içinde `openBubble` fonksiyonunun üstüne balonun nesnenin üstünde ortalandığını, ekran kenarlarına sıkıştırıldığını ve üstte sığmazsa altına açıldığını anlatan yorum eklendi; davranış değişmedi.

## 2026-12-31
- script.js başındaki `ROOM_WIDTH`, `ROOM_HEIGHT`, `MIN_ZOOM`, `MAX_ZOOM`, `PAN_STEP` ve `ZOOM_STEP` sabitlerine ne anlama geldiklerini anlatan kısa satır sonu yorumları eklendi; davranış değişmedi.

## 2026-12-30
- script.js içinde `findHotspotAt` fonksiyonunun üstüne nesne seçiminin öncelik sırasına göre yapıldığını ve eşleşme yoksa `null` döndürdüğünü anlatan yorum eklendi; davranış değişmedi.

## 2026-12-29
- script.js içinde `clampPan` fonksiyonunun üstüne kaydırma sınırlarının nasıl hesaplandığını (`PAN_MARGIN` payı, görsel sahneden küçükse 0) anlatan yorum eklendi; davranış değişmedi.

## 2026-12-28
- script.js içinde `naturalFromPointer` fonksiyonunun üstüne ekran koordinatını doğal oda pikseline çevirdiğini ve oda dışında `null` döndürdüğünü anlatan yorum eklendi; davranış değişmedi.

## 2026-12-27
- script.js içinde `getImageRect` fonksiyonunun üstüne döndürdüğü değerleri (konum, boyut, `scale`, `baseScale`) açıklayan yorum eklendi; davranış değişmedi.

## 2026-12-26
- script.js içinde `hotspots` listesinin üstüne nesne alanlarını (`x`, `y`, `w`, `h`, `cutout`, `priority`) açıklayan yorum eklendi; davranış değişmedi.

## 2026-12-25
- script.js içinde `alphaHit` fonksiyonunun üstüne hitmask veri biçimini ve koordinat sistemini anlatan açıklama yorumu eklendi; davranış değişmedi.

## 2026-12-24
- script.js içinde `openBubble` fonksiyonundaki gereksiz `margin` takma adı kaldırılıp doğrudan `BUBBLE_MARGIN` sabiti kullanıldı; davranış değişmedi.

## 2026-12-23
- script.js içinde `openBubble` fonksiyonunda balon nesnenin altına açılırken kullanılan 20 px boşluk `BUBBLE_BELOW_GAP` sabitine alındı; davranış değişmedi.

## 2026-12-22
- script.js içinde `openBubble` fonksiyonundaki 12 px kenar boşluğu ve 14 px nesne aralığı `BUBBLE_MARGIN` ve `BUBBLE_GAP` sabitlerine alındı; davranış değişmedi.

## 2026-12-21
- script.js içinde `clampPan` fonksiyonunda iki yerde tekrarlanan 40 px kaydırma payı `PAN_MARGIN` sabitine alındı; davranış değişmedi.

## 2026-12-20
- script.js içinde yön tuşu işleyicilerinde tekrarlanan pan + yenileme kodu `panBy(dx, dy)` yardımcı fonksiyonuna alındı; davranış değişmedi.

## 2026-12-19
- script.js içinde 4 yerde tekrarlanan 0.12 yakınlaştırma adımı `ZOOM_STEP` sabitine alındı; davranış değişmedi.

## 2026-12-18
- README.txt'teki klavye kısayolları listesine, Ctrl/Cmd/Alt ile basılan tuşların sahne tarafından yok sayıldığı notu eklendi.

## 2026-12-17
- README.txt'e klavye kısayolları (Esc, yön tuşları, +/-, D) bölümü eklendi; kısayollar artık belgelenmiş durumda.

## 2026-12-16
- Beşiktaş forması balonundaki metinde, satır atlatmak için kullanılan uzun boşluk dizisi gerçek bir satır sonuyla değiştirildi; "Şenol Güneş :" yazımı "Şenol Güneş:" olarak düzeltildi.

## 2026-12-15
- Bilgisayar ve PS5 balonlarındaki metinlerin sonuna eksik nokta eklendi; diğer balonlarla tutarlı hale getirildi.

## 2026-12-14
- Film, dizi ve oyun balonlarındaki metinlerde noktalama düzeltildi (virgül öncesi boşluklar, "The Northman" yazımı, "Jurassic World" büyük harfi).

## 2026-12-13
- Klavye kısayolları artık Ctrl/Cmd/Alt ile birlikte basılınca çalışmıyor; böylece Ctrl+D (yer imi) veya Ctrl++ (tarayıcı zoom'u) debug modunu açmıyor ve sahneyi yakınlaştırmıyor.

## 2026-12-12
- README.txt içindeki nesne sayacı 0/8 yerine gerçek nesne sayısına (0/9) göre düzeltildi.

## 2026-12-11
- Bilgisayar balonundaki metinde yazım/noktalama düzeltildi (cümle başı büyük harf, gereksiz boşluklar).
