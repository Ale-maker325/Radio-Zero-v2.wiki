# 🛠️ Интеграция платы Mesh_Zero v2 в Meshtastic

Эта инструкция описывает, как прошить плату готовой прошивкой либо добавить поддержку платы в проект Meshtastic и собрать прошивку с использованием PlatformIO.

---

## 📷 Внешний вид

<img src="https://raw.githubusercontent.com/Ale-maker325/Radio-Zero-v2/master/FOTO/Mesh_Zero v2.jpg" width="100%"/>

---

## 📁 Прошивка предварительно собранной прошивки *.bin

1. Прейдите по [ссылке](https://github.com/Ale-maker325/Radio-Zero-v2/blob/master/Meshtastic/firmware/E32_400M33S_beta_version/2.7.15), чтобы скачать собранную **firmware.factory.bin** стабильную версию прошивки 2.7.15 для платы с модемом **E32**, либо перейдите по [ссылке](https://github.com/Ale-maker325/Radio-Zero-v2/blob/master/Meshtastic/firmware/E22_400M30S_beta_version/v_2.7.15), чтобы скачать собранную прошивку для платы с модемом **E22**
2. Прошейте в программе [**Flash Download Tool**](https://docs.espressif.com/projects/esp-test-tools/en/latest/esp32/production_stage/tools/flash_download_tool.html), выбрав контроллер **ESP32S3**, и файл: **firmware.factory.bin** как показано на [рисунке](https://github.com/Ale-maker325/Radio-Zero-v2/blob/master/Meshtastic/firmware/firmware_boot.jpg)
3. Переведите плату в режим прошивки при помощи кнопок **BOOT/RESET**
4. Перед загрузкой прошивки не забудьте выполнить **ERASE** , дождитесь его окончания и после прошейте прошивку: **START**

---

## 📁 Определения в прошивке

1. Пины подключения дисплея OLED SSD1306 0.96

     - SDA - 3
     - SCL - 5

2. Остальные настройки осуществляются через [**Meshtastic Web**](https://meshtastic.org/docs/software/web-client/) либо через командную строку на компьютере [**Meshtastic CLI**](https://meshtastic.org/docs/software/python/cli/installation/), либо через приложение на телефоне

---

## 📦 Самостоятельная сборка прошивки платы в Visual Studio Code

Meshtastic использует [PlatformIO](https://platformio.org/) — кроссплатформенную среду разработки для микроконтроллеров.

🔗 Источники
https://meshtastic.org/docs/development/firmware/build/

### Шаги:

1. Установите PlatformIO (через Visual Studio Code или вручную).

2. Клонируйте репозиторий прошивки Meshtastic:
   ```bash
   git clone https://github.com/meshtastic/firmware.git
   cd firmware
   git submodule update --init

3. 	Обновите репозиторий:
    ```bash
    git pull --recurse-submodules

4. 	Откройте папку  в Visual Studio Code.

5. Переключите репозиторий на нужную ветку разработки ПО (например стабильная ветка 2.6.12 beta либо оставайтесь на текущей альфа версии разработки)


## 📁 Добавление платы Mesh_Zero v2

1. Создайте папку для платы в каталоге **variants** : **E32_400_MESH_V2**
> Вы можете назвать папку как угодно по-своему, но в таком случае в файле [**platformio.ini**](https://github.com/Ale-maker325/Radio-Zero-v2/blob/master/Meshtastic/platformio.ini) вам придётся скорректировать некоторые строки с упоминанием **E32_400_MESH_V2** на такое же название

2. Скопируйте файлы конфигурации из [**папки Meshtastic**](https://github.com/Ale-maker325/Radio-Zero-v2/blob/master/Meshtastic/) в свою созданную папку

   - variant.h
   - platformio.ini
   - pins_arduino.h

Вставьте их в созданную папку **E32_400_MESH_V2** ,после этого перезапустить Visual Studio Code

3. Откройте палитру команд:
   - Windows: **Ctrl+Shift+P**

4. Выберите плату **E32_400_MESH_V2** в меню внизу экрана, 
5. Сборка:
    PlatformIO: Build
6. Загрузка прошивки:
    PlatformIO: Upload
---



## 📁 Таблица соответствия мощностей работы модема **Ebyte E32-400M33S**

| Мощность в прошивке   | Выдаваемая мощность,dBm |
|-----------------------|-------------------------|
| 2                     | 22.4 (174 mW)           |
| 6                     | 26.4 (437 mW)           |
| 10                    | 29.3 (850 mW)           |
| 12                    | 30.4 (1096 mW)          |
| 13                    | 31   (1260 mW)          |
| 14                    | 31.4 (1380 mW)          |
| 15                    | 31.8 (1510 mW)          |
| 16                    | 32.1 (1620 mW)          |
| 17                    | 32.3 (1670 mW)          |
| 20                    | 32.7 (1862 mW)          |

> * Измерения проводились при питании через USB, при этом напряжение просаживалось до 4.6 вольт *
> * Вполне возможны неточности измерений

1. В стандартной прошивке Мештастик для региона **UA_433** не поддерживается установка мощности больше 10.
2. Для того, чтобы мощность была более 10, необходимо редактировать код проекта. Для этого зайдите прочитайте [**инструкцию**](https://wikimesh.in.ua/uk/%D0%BD%D0%B0%D0%BB%D0%B0%D1%88%D1%82%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F/%D0%97%D0%B1%D1%96%D0%BB%D1%8C%D1%88%D0%B5%D0%BD%D0%BD%D1%8F_%D0%BF%D0%BE%D1%82%D1%83%D0%B6%D0%BD%D0%BE%D1%81%D1%82%D1%96).
4. Настройка мощности **1** не работает с данным передатчиком. Минимальная мощность: **2 (174 mW)**
---