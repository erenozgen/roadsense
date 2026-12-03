# RoadSense — Akıllı Yol Bozukluğu ve Çukur Tespit Sistemi

Araca takılan, yoldaki çukurları ve bozuklukları otomatik olarak tespit edip konumlarını kaydeden düşük maliyetli bir IoT sistemi.

*Balıkesir Üniversitesi · Yapay Zeka Operatörlüğü · Nesnelerin İnterneti dersi projesi (2026)*

![RoadSense prototipi](prototip.jpeg)

## Problem
Yol bozuklukları genellikle vatandaş şikayetleri veya periyodik denetimlerle fark edilir. Bu da tespitin ve onarımın gecikmesine yol açar. RoadSense, sürücünün hiçbir şey yapmasına gerek kalmadan bu süreci otomatikleştirir.

## Nasıl çalışır?
1. **MPU6050 ivmeölçer** (I2C), araç ilerlerken üç eksende titreşimi ölçer.
2. Z eksenindeki ivmenin **hareketli ortalaması** üzerinden hesaplanan **eşik değeri** aşıldığında çukur tespit edilir. Yanlış alarmları azaltmak için bir zaman penceresi kullanılır.
3. **GPS modülü** (Gy-NEO6MV2, UART) çukurun enlem ve boylamını alır.
4. Zaman, konum ve ivme bilgisi **SD karta CSV olarak** yazılır. Sistem internet bağlantısı gerektirmez.
5. Normal durumda **yeşil LED** yanar. Çukur tespit edildiğinde **kırmızı LED** yanar ve **buzzer** öter.
6. Toplanan veriler Python (pandas + Folium) ile **harita üzerinde** gösterilir.

## Devre şeması
![Devre şeması](devre-semasi.jpeg)

## Donanım
| Bileşen | Görevi |
|---|---|
| ESP32 geliştirme kartı | Ana mikrodenetleyici |
| MPU6050 | İvme ve titreşim ölçümü |
| Gy-NEO6MV2 GPS | Konum verisi |
| Mikro SD kart modülü (SPI) | Verilerin kaydı |
| LED, buzzer, 220 Ω direnç | Sesli ve görsel uyarı |
| 4WD araç kiti + L298N motor sürücü | Test platformu |
| Pil / powerbank | Güç kaynağı |

## Dosyalar
- `prototip.jpeg`: çalışır prototipin fotoğrafı
- `devre-semasi.jpeg`: devre bağlantı şeması
- `RoadSense_On_Tasarim_Raporu_V5`: ön tasarım raporu (problem, yöntem, malzeme listesi, iş planı)

## Ekip
- İsmail Ali Aslan
- Eren Özgen
- Emin Burak Öztürk

Danışman: Öğr. Gör. Ali Erfidan
