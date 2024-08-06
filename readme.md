![Banner](./assets/banner.png)

# Otto DIY Robot Arduino Kütüphanesi

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
![version](https://img.shields.io/badge/version-13.0-blue)

Bu depo, Arduino uyumlu kartlar için ana Otto DIY robot kütüphanelerini içerir. [Otto DIY robot](https://www.ottodiy.com/)

:star: Bana GitHub'da yıldız verin, bu bana yardımcı olur!

![Kurulum](./assets/kurulum.png)

## Kurulum

1. [Otto-Library.zip Kütüphanesini İndirin](https://github.com/OttoDIY/OttoDIYLib/archive/master.zip).
2. Arduino IDE'yi açın ve **Sketch > Include Library > Add .ZIP Library** yolunu izleyin. Açılır menüden "Add .ZIP Library" seçeneğini seçin.
3. İndirdiğiniz .zip dosyasını bulun ve açın.
4. Ana pencerede, alt kısımda kütüphanenin başarıyla yüklendiğini belirten bir mesaj göreceksiniz.
5. Doğru şekilde yüklendiğini doğrulamak için **Sketch > Include Library** menüsüne gidin; kütüphaneyi menünün en altında göreceksiniz.

Artık Otto örnek kodlarını kullanmaya hazırsınız! Ayrıntılar için **File > Examples > OttoDIYLib** menüsüne bakabilirsiniz veya kütüphaneleri başka yollarla yüklemek için [bu bağlantıyı](https://www.arduino.cc/en/Guide/Libraries) ziyaret edebilirsiniz.

Hızlı kurulum için, bu kütüphaneyi Arduino Yöneticisinde `Otto DIYLib` olarak bulabilirsiniz (uyumsuz kütüphaneleri kullanmamaya dikkat edin).

![Uyumluluk](./assets/uyumluluk.png)

## Uyumlu Donanım Kartları


| **Arduino Kartları**    | **Diğer Kartlar** |
|-------------------------|-------------------|
| `Arduino Nano`            | `ESP8266`         |
| `Arduino Uno`             | `ESP32`           |
| `Arduino Micro`           |                   |
| `Arduino Mega`            |                   |
| `Arduino Mini`            |                   |
| `Arduino Leonardo`        |                   |
| `Arduino Nano Every`      |                   |

![Yapi](./assets/yapi.png)

## Yapı

Otto gibi 4 motorlu bacakları olan ikiayaklı robotlar için temel kütüphaneler:

| **Kütüphane**         | **İşlevi**                                                     |
|-----------------------|----------------------------------------------------------------|
| `Otto.h` & `Otto.cpp` | Tüm ana işlevleri içerir                                       |
| `Otto_gestures.h`     | Tüm jest işlevlerini içerir                                    |
| `Otto_mouths.h`       | Tüm ağız işlevlerini içerir                                    |
| `Otto_sounds.h`       | Tüm ses işlevlerini içerir                                     |
| `Otto_matrix.h`       | Tüm matrix (led matris) işlevlerini içerir                     |
| `Oscillator.h`        | Servo motorların "düzgün" hareketi için ana algoritmayı içerir |
| `SerialCommand.c`     | Yazılım seri iletişim için Bluetooth iletişimi içerir          |

Bu kütüphaneler, Otto robotunun tüm temel işlevlerini yerine getirmesini sağlar.

![Kutuphane](./assets/kutuphane.png)


### Kütüphane Ekleme

```cpp
#include <Otto.h>-
Otto Otto;
```

![Devre](./assets/devre.png)

### Pin Tanımları

Bu, örneklerde AVR Arduino kartları için servo motorlar ve buzzer için varsayılan sinyal bağlantılarıdır, ayrıca pin numarasını değiştirirseniz farklı pinlere bağlayabilirsiniz.

```cpp
#define LeftLeg 2 // Sol bacak pin
#define RightLeg 3 // Sag bacak pin
#define LeftFoot 4 // Sol ayak pin
#define RightFoot 5 // sag ayak pin
#define Buzzer 13 //buzzer pin
#define echo 9 //hc-sr signaş pin
#define trig 8 //hc-sr signal pin
```

![Baslatma](./assets/baslatma.png)


### Başlatma

Programı başlattığınızda, servo motor kalibrasyonunu kullanarak `init` fonksiyonunun çağrılması gerekir.<br/>`home` fonksiyonu ile başlangıçta servo motorları ev konumlarına yerleştirmek en iyisidir. 

```cpp
void setup() {
   Otto.init(LeftLeg, RightLeg, LeftFoot, RightFoot, true, Buzzer);
   Otto.home();
}
```
`home()` fonksiyonu, servoları merkez pozisyonuna hareket ettirir, Otto nötr pozisyonda durur.

<p align="center">
  <a href="https://www.github.com/ahmetakifcetin/" target="_blank" rel="noreferrer"><img src="./assets/fonksiyonlar.png" alt="my banner"></a>
</p>

## Ön Tanımlı Fonksiyonlar:
Kütüphanede birçok önceden yapılandırılmış hareket bulunmaktadır:

![Hareketler](./assets/hareketler.png)

### Hareketler:
Bu, 4 servo motorun kullanımını içeren ve osilasyon kütüphanesinin sinerjik olarak bir araya geldiği ve düzgün hareketlerle birleştiği eylemlerdir. pratensis `()` içindeki değerleri değiştirerek hareketin hızını, yönünü ve büyüklüğünü değiştirebilirsiniz.


## Kurulum

1. [Otto-Library.zip Kütüphanesini İndirin](https://github.com/OttoDIY/OttoDIYLib/archive/master.zip).
2. Arduino IDE`yi açın ve **Sketch > Include Library > Add .ZIP Library** yolunu izleyin. Açılır menüden "Add .ZIP Library" seçeneğini seçin.
3. İndirdiğiniz .zip dosyasını bulun ve açın.
4. Ana pencerede, alt kısımda kütüphanenin başarıyla yüklendiğini belirten bir mesaj göreceksiniz.
5. Doğru şekilde yüklendiğini doğrulamak için **Sketch > Include Library** menüsüne gidin; kütüphaneyi menünün en altında göreceksiniz.

Artık Otto örnek kodlarını kullanmaya hazırsınız! Ayrıntılar için **File > Examples > OttoDIYLib** menüsüne bakabilirsiniz veya kütüphaneleri başka yollarla yüklemek için [bu bağlantıyı](https://www.arduino.cc/en/Guide/Libraries) ziyaret edebilirsiniz.

Hızlı kurulum için, bu kütüphaneyi Arduino Yöneticisinde `Otto DIYLib` olarak bulabilirsiniz (uyumsuz kütüphaneleri kullanmamaya dikkat edin).

![Ornekler](./assets/ornekler.png)



##### Örnek:
```cpp
Otto.walk(2, 1000, 1);
```
Bu örnekte `2` adım, `1000` "ZAMAN" milisaniye ve ileri yürüme yapacaktır.

For example changing T value: Slow=2000 Normal=1000 Fast= 500

```cpp
Otto.turn(steps, T, dir);
```
(adım sayısı, T, sola veya -1 sağa)

```cpp
Otto.bend (steps, T, dir);
```

(adım sayısı, T, 1 sol eğim veya -1 sağ eğim)

```cpp
Otto.shakeLeg (steps, T, dir);
```
(adım sayısı, T, 1 sol eğim veya -1 sağ eğim)

```cpp
Otto.jump(steps, T);
```
(adım sayısı yukarı, T) burada bir dir parametresi yoktur, Otto gerçekten zıplamaz ;P

![Danslar](./assets/danslar.png)

### Danslar:

Hareketler gibi ama daha eğlenceli! dansı daha ilginç hale getirmek için yeni bir parametre olan `h` "hareketlerin yüksekliği veya büyüklüğü" ayarlayabilirsiniz.


```cpp
Otto.moonwalker(steps, T, h, dir);
```
(adım sayısı, T, h, 1 sola veya -1 sağa)

`h`: 15 ile 40 arasında değiştirebilirsiniz


##### Örnek:
```cpp
Otto.moonwalker(3, 1000, 25,1);
```
(adım sayısı, T, h, 1 sola veya -1 sağa)

`h`: 20 ile 50 arasında değiştirebilirsiniz

```cpp
Otto.crusaito(steps, T, h, dir);
```
(adım sayısı, T, h, 1 sola veya -1 sağa)

`h`: 15 ile 40 arasında değiştirebilirsiniz

```cpp
Otto.flapping(steps, T, h, dir);
```
(adım sayısı, T, h, 1 öne veya -1 arkaya)

`h`:  10 ile 30 arasında değiştirebilirsiniz

```cpp
Otto.swing(steps, T, h);
```
`h`: 0 ile 50 arasında değiştirebilirsiniz


```cpp
Otto.tiptoeSwing(steps, T, h);
```
`h`: 0 ile 50 arasında değiştirebilirsiniz

```cpp
Otto.jitter(steps, T, h);
```
`h`: 5 ile 25 arasında değiştirebilirsiniz

```cpp
Otto.updown(steps, T, h);  
```
`h`: 0 ile 90 arasında değiştirebilirsiniz

```cpp
Otto.ascendingTurn(steps, T, h);
```
`h`: 5 ile 15 arasında değiştirebilirsiniz

![Sesler](./assets/sesler.png)

### Sesler:

```cpp
Otto.sing(songName);
```
Yalnızca () içinde ne olduğunu değiştirerek, sesleri kolayca 19 farklı taneyle değiştirebiliriz.Kopyalayıp yapıştırarak yeni bir satıra yapıştırarak sesleri istediğiniz kadar yapabilirsiniz.

##### Sing Fonksiyonu

Aşağıdaki fonksiyonlarla Otto`nun çeşitli sesler çıkarmasını sağlayabilirsiniz:

| **Fonksiyon**         | **Açıklama**               |
|-----------------------|---------------------------|
| `S_connection`        | Bağlantı sesi              |
| `S_disconnection`     | Bağlantı kesilme sesi      |
| `S_buttonPushed`      | Düğme basıldığında çalar   |
| `S_mode1`             | Mod 1 sesi                 |
| `S_mode2`             | Mod 2 sesi                 |
| `S_mode3`             | Mod 3 sesi                 |
| `S_surprise`          | Sürpriz sesi               |
| `S_OhOoh`             | "Oh Ooh" sesi              |
| `S_OhOoh2`            | İkinci "Oh Ooh" sesi       |
| `S_cuddly`            | Kucaklaşma sesi            |
| `S_sleeping`          | Uyuma sesi                 |
| `S_happy`             | Mutlu sesi                 |
| `S_superHappy`        | Süper mutlu sesi           |
| `S_happy_short`       | Kısa mutlu sesi            |
| `S_sad`               | Üzgün sesi                 |
| `S_confused`          | Kafası karışmış sesi       |
| `S_fart1`             | İlk osuruk sesi            |
| `S_fart2`             | İkinci osuruk sesi         |
| `S_fart3`             | Üçüncü osuruk sesi         |

Her bir fonksiyonu kullanarak Otto`nun farklı sesler çıkarmasını sağlayabilirsiniz.

Otto, `sing` işleviyle birçok ses çıkarabilir:
```cpp
Otto._tone(10, 3, 1);
```
(notFrekansı, notSüresi, sessizSüre)

```cpp
Otto.bendTones (100, 200, 1.04, 10, 10);
```
(başlangıçFrekansı, sonFrekans, oran, notSüresi, sessizSüre)

![Jestler](./assets/jestler.png)

### Jestler

Son olarak, Otto'nun favori özelliği olan jestleri öğreniyoruz. Jestler, şarkı ve yürüyüş gibi işlevlerin bir kombinasyonudur ve Otto'nun duygularını ifade etmek için kullanılır. Eğer bir LED matris ekranınız varsa, bu jestler robotun ağzında gösterilebilir.

```cpp
Otto.playGesture(gesture);
```

| Jest           | Açıklama    |
|----------------|-------------|
| `OttoHappy`      | Mutlu       |
| `OttoSuperHappy` | Süper mutlu |
| `OttoSad`        | Üzgün       |
| `OttoVictory`    | Zafer       |
| `OttoAngry`      | Kızgın      |
| `OttoSleeping`   | Uyuyan      |
| `OttoFretful`    | Endişeli    |
| `OttoLove`       | Aşık        |

Gördüğünüz gibi, çok basit, ama yaptığı şey oldukça ileri düzeydedir.

![Lisans](./assets/lisans.png)

## Lisans

OttoDIYLib, GPL Açık Kaynak lisansı şartlarına tabidir ve ücretsiz olarak sunulmaktadır.

<a href="https://discord.gg/akif"><img src="https://images.squarespace-cdn.com/content/v1/5cd3e3917046805e4d6700e3/1560193788834-KYURUXVSZAIE4XX1ZB2F/ke17ZwdGBToddI8pDm48kK6MRMHcYvpidTm-7i2qDf_lfiSMXz2YNBs8ylwAJx2qLijIv1YpVq4N1RMuCCrb3iJz4vYg48fcPCuGX417dnbl3kVMtgxDPVlhqW83Mmu6GipAUbdvsXjVksOX7D692AoyyEsAbPHhHcQMU6bWQFI/join_discord_button_small.png" width="25%"></a>

![Katkıda Bulunma](./assets/katki.png)

<p style="text-align: center;">
  Tüm katkıda bulunanlarımıza büyük teşekkürler.<br>
  <a href="https://github.com/ahmetakifcetin" target="_blank"><strong>@ahmetakifcetin</strong></a>&nbsp; 
  <a href="https://github.com/otto" target="_blank"><strong>@otto</strong></a>
</p>


## Nasıl Katkıda Bulunulur

Bu projeye katkıda bulunmak, büyük bir memnuniyetle karşılanır. Katkılarınızı sağlamak için şu adımları takip edebilirsiniz:

1. **Sorunları Belirleyin ve Test Edin**: Bir hata veya sorun bulursanız, önce testi gerçekleştirin ve ardından bir sorun raporu oluşturun.
2. **Hataları Çözün**: Sorunları veya diğer hataları çözmenize yardımcı olun ve çözümünüzü paylaşın.
3. **Kodu İyileştirin**: Kodun kalitesini artırmak için iyileştirmeler yapın ve bunları projeye dahil edin.

Katkıda bulunmak için [temel olarak çatallama](https://help.github.com/tr/articles/fork-a-repo) yaparak, değişikliklerinizi taahhüt ederek ve [çekme istekleri](https://help.github.com/tr/articles/about-pull-requests) ile gönderebilirsiniz. Lütfen bir değişiklik günlüğü ve iletişim bilgilerinizi dosya başlığına eklemeyi unutmayın.

Tüm katkılarınız için şimdiden teşekkürler!


