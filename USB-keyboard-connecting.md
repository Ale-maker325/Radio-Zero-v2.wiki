# 🛠️ Подключение USB клавиатуры к плате Meshtastic

Проект устройства, позволяющего подключать USB клавиатуру к проекту Мештастик основан на плате RP2350-USB-A от компании [***Waveshare***](https://www.waveshare.com/wiki/RP2350-USB-A?srsltid=AfmBOorGaqysOpFnM2wFEVh_UYRQFEb9u1tHrLPn73ygw6TH8sVaCEyp)
---
<img src="https://raw.githubusercontent.com/Ale-maker325/Radio-Zero-v2/master/Meshtastic/USB keyboard/RP2350.jpg" width="30%"/>
---

_Плата выступает в качестве USB хоста. Принимает сигналы от USB клавиатуры и передаёт по I2C на устройство сигналы нажатия клавишь_

---
Пины I2C на плате ***RP2350-USB-A:***
```cpp
   SDA_PIN   4        
   SCL_PIN   5       
```
_Следует также учитывать, что клавиатура USB и плата RP2350-USB-A должны запитываться от 5V выхода с платы Radio-Zero-v2_

В качестве пинов для подключения со стороны ***Radio-Zero-v2*** используются пины:
```cpp
   SCL2 42
   SDA2 41
```

Поскольку на этих пинах и на контроллере RP2350-USB-A отсутствуют резисторы подтяжки, необходимо во избежание глюков подключить какой-либо дешевый датчик I2C. Лично я использовал датчик BME280. Это обеспечит наличие подтягивающих резисторов. Также вам не лишним будет обратить пристальное внимание на эту [**статью**](https://qsantos.fr/2025/11/21/fixing-the-rp2350-usb-a-not-working-as-usb-host/)

 - Прошивка для RP2350-USB-A находится [здесь](https://github.com/Ale-maker325/Radio-Zero-v2/blob/master/Meshtastic/USB%40keyboard/firmware)
 - Прошивку с поддержкой USB клавиатуры для платы ***Radio-Zero-v2*** найдете в описании [здесь](https://github.com/Ale-maker325/Radio-Zero-v2/wiki/Meshtastic/)

---

### 📁 Функциональность прошивки

Прошивка поддерживает полную USB клавиатуру за исключением нескоторых функциональных клавиш, которые не имеют функций в прошивке Мештастик. Поддерживается раскладка двух языков: украинский и английский. Раскладка переключается клавишей **F2**. Поддерживаются клавиши **ENTER, BACKSPACE, ESC, Shift, Caps Lock, TAB, Alt, Ctrl** и прочие. В общем все как в клавиатуре.
На данный момент прошивка проходит испытания и отладку. Но в существующем виде вполне работоспособна.

---

### 🛠️ Вид устройства и тесты

<img src="https://raw.githubusercontent.com/Ale-maker325/Radio-Zero-v2/master/Meshtastic/USB keyboard/PHOTO/IMG_20260715_203545.jpg" width="30%"/>
<img src="https://raw.githubusercontent.com/Ale-maker325/Radio-Zero-v2/master/Meshtastic/USB keyboard/PHOTO/IMG_20260715_203557.jpg" width="30%"/>
<img src="https://raw.githubusercontent.com/Ale-maker325/Radio-Zero-v2/master/Meshtastic/USB keyboard/PHOTO/IMG_20260715_203516.jpg" width="30%"/>
<img src="https://raw.githubusercontent.com/Ale-maker325/Radio-Zero-v2/master/Meshtastic/USB keyboard/PHOTO/IMG_20260715_203458.jpg" width="30%"/>


- 🏠 [**назад на страницу репозитория**](https://github.com/Ale-maker325/Radio-Zero-v2)