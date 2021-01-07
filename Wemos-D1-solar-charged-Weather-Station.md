Bilgisyara bağlamadan Websayfası üzeri update yapılabilen güneş paneli ile şarj olan hava durumu projesi.
Hava tahmini yapılmamaktadır. Sadece güncel veriler her 1 saatte bir okunup blynk servr'lerine iletilmektedir. 
Blynk app ile veriler anlık ve grafik olarak gösterlir. 

OTA üzeri update yapmak için kod içinde firmware numarası bir artırılır. oluşturulan firmware dosyası websayfasına yüklenir , versiyon dosyası içerisindeki rakam 1 artırılır ve web sayfasına yüklenir. 
OTA güncelleme için kod ilk kez usb kablo ile yüklenmelidir. Kod içerisinde örnekte olduğu gibi güncel firmware nereden indirilecekse belirtilmelidir.

OTA güncelleme işlemini yapmayacaksanız da hava durumu sensörleri okunup Blynk Server'a iletilecektir. 

kod her başladığında güncel firmware var mı diye bakar. varsa günceller yoksa verileri okuyup tekrar uyanmak üzere pil şarjını korumak maksadıyla deepsleep uyku moduna dalar.





/************************************************************

  3.7 V Lipo at 3.3 V NodeMCU / VCC UV Sensor / VCC BME 280

  GND Lipo at GND NodemCU / GND UV Sensor / GND BME 280

  A0 to A Out UV Sensor

  D0 to RST at Arduino for wakinp up from deepsleep

  D1 to SCL BME280

  D2 to SDA BME280

  change in library Adafruit_BME280.h default adress >>> #define BME280_ADDRESS (0x77) in >>> #define BME280_ADDRESS (0x76)

***************************************************************/

![](https://github.com/Seelenkind/Wemos-D1-hava-durumu/blob/main/resimler/1.jpg)

![](https://github.com/Seelenkind/Wemos-D1-hava-durumu/blob/main/resimler/2.jpg)

![](https://github.com/Seelenkind/Wemos-D1-hava-durumu/blob/main/resimler/3.jpg)

![](https://github.com/Seelenkind/Wemos-D1-hava-durumu/blob/main/resimler/4.jpg)

![](https://github.com/Seelenkind/Wemos-D1-hava-durumu/blob/main/resimler/5.jpg)

![](https://github.com/Seelenkind/Wemos-D1-hava-durumu/blob/main/resimler/6.jpg)