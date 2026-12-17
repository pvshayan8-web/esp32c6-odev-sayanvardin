![Başlık](fotolar/odev_baslik.jpg) 


# ESP32-C6 Geliştirme Kartı - Şayan Vardin

**Quantum Robotics Elektrik-Elektronik Takımı – Devre Tasarımı Ödev 1**  
**Eğitim:** [Ege (@hegheyuxel)](https://github.com/hegheyuxel)  
**EE Kaptanı:** Ulaş Abaş

---

## Seçenek
**Seçenek A – Devkit**

---

## Kart Hakkında
Bu proje, ESP32-C6-MINI-1 modülü üzerine kurulu, 2 katmanlı özel bir geliştirme kartıdır. Kart, USB-C üzerinden 5V ile beslenir ve ESP32-C6'nın dahili USB arayüzü sayesinde harici bir UART dönüştürücüye ihtiyaç duymadan doğrudan programlanabilir. Üzerinde ESD koruması, 3.3V LDO regülatör, RESET/BOOT butonları, güç ve kullanıcı LED'leri ile tüm boşta kalan GPIO pinlerine erişim sağlayan 2.54 mm pin header'lar bulunmaktadır.

---

## Blok Diyagramı
![Blok diyagramı](fotolar/blok_diagram.jpeg)

---

## Seçilen Parçalar

| Blok | Parça | Neden seçtim |
| :--- | :--- | :--- |
| **Modül** | `ESP32-C6-MINI-1` | Dahili flash, kristal ve PCB anteni sayesinde harici RF tasarımı gerektirmiyor. |
| **USB-C Konnektör** | `HRO TYPE-C-31-M-12` | 16 pinli USB 2.0 Type-C girişi; 5V besleme ve ters/düz takılabilen veri aktarımı için (CC1/CC2 üzerinde 5.1 kΩ dirençlerle). |
| **ESD Koruması** | `USBLC6-2SC6` | USB 2.0 D+, D- ve VBUS hatları için düşük kapasitanslı elektrostatik deşarj koruması. |
| **3.3V LDO** | `AMS1117-3.3` | 5V'tan 3.3V'a 1A'e kadar akım verebiliyor; Wi-Fi açıkken oluşan akım sıçramaları için 500 mA üstü gereksinimi karşılıyor. |
| **Butonlar (RESET/BOOT)** | `SW_SPST_TL3342` | EN (10 kΩ + 1 µF RC devresi ile reset) ve IO9 (boot modu) için kompakt 2 pinli SMD tactile butonlar. |
| **LED'ler** | `0603 SMD LED` | Güç göstergesi (D1, 330 Ω) ve kodla kontrol edilebilir kullanıcı LED'i (D2 – IO20, 220 Ω) için. |
| **Pin Headerlar** | `2x 1x12 (2.54 mm)` | Boşta kalan tüm GPIO'lar, TXD0/RXD0, +3.3V, 5V (VBUS) ve GND hatlarına kolay erişim için. |

---

## Şematik ve PCB
![Şematik](fotolar/odev_sematik1.png)  
![PCB](fotolar/odev_pcb1.png)  
![3D](fotolar/odev_pcb2.png)  

**Şematik PDF:** [fotolar/sematik_pdf.pdf](fotolar/sematik_pdf.pdf)

---

## ERC / DRC
![ERC](fotolar/odev_sematik2.png)  
![DRC](fotolar/odev_pcb3.png)

---

## Yapay Zeka Kullanımı
Yüzde yüz ai kullanımı sadece readme ve blok diagramındadır, ai'dan soru cevap şeklinde takıldığım yerlerde fikir aldım, hiç agentic kullanmadım. pcb çizimini inat edip kendim çizmeye çalışsam da sonlara doğru kafayı yedim ve autorouting kurdum ettim o son bağlantıları yaptı.
kicad arayüzüyle tanış olmamda çok yararlı oldu(bir tane daha bunun gibi proje yapsam kendime intermediate derim). datasheet okumda biraz daha gelişmem lazım.
Gayet zorlayıcı ama aynı oranda da eğitici bir ödev oldu, ellerine sağlık Hüseyin

---

## Karşılaştığım Sorunlar
- **ERC Güç Pini Hatası:** Şematik kontrolünde `VBUS` ve `GND` hatları için *"Input Power pin not driven by any Output Power pins"* hatası alındı. → `VBUS` ve `GND` hatlarına `PWR_FLAG` sembolleri eklenerek ERC 0 hata ile tamamlandı.
- **Kart Sınırı ve Kenar Boşluğu (`Edge.Cuts`):** İlk yerleşimde `J2` pin header'ı kartın sol kenarına çok yakındı ve USB-C konnektörü kenardan içeride kalmıştı. → `Edge.Cuts` çerçevesi sol ve sağdan genişletildi, alt kenar USB-C konnektörü ile hizalandı ve `B.Cu` üzerindeki `GND` bakır alanı yeniden dolduruldu.
- **Anten Yasak Bölgesi (Keepout) İhlali:** İlk DRC testinde `+3.3V` ve `J2-Pin_1` yolları ESP32-C6 anten keepout alanının köşesinden geçiyordu. → İlgili yollar yasak bölgenin dışından yeniden çekilerek DRC 0 hata ile geçildi.
