# Leafony PlatformIO Sample Projects

LeafonyをPlatformIO（VS Code）で開発するためのサンプルプロジェクト集です。マイコンリーフごとに `avr/`・`esp32/`・`stm32/` に分かれています。

PlatformIO sample projects for Leafony, grouped by MCU leaf (`avr/`, `esp32/`, `stm32/`). Guides are available at [Leafony Docs](https://docs.leafony.com/en/).

## 使い方

1. [開発環境の設定](https://docs.leafony.com/environment/) に沿ってVS CodeとPlatformIOを準備します。
2. このリポジトリをダウンロードまたは `git clone` します。
3. PlatformIOの「Open Project」で、使いたいプロジェクトのフォルダ（`platformio.ini` がある階層）を開きます。
4. Build → Upload の順に実行します。必要なライブラリは `platformio.ini` の `lib_deps` から自動で取得されます。

## プロジェクト一覧

「—」は解説ページがまだないプロジェクトです。

### AVR（AP01 AVR MCU）

| プロジェクト | 解説ページ |
| --- | --- |
| [Accelerometer_Pjt](./avr/Accelerometer_Pjt) | [AVR MCU：PlatformIOの設定](https://docs.leafony.com/environment/avr/platformio/) |
| [Battery_Voltage_Pjt](./avr/Battery_Voltage_Pjt) | — |
| [Blink_Pjt](./avr/Blink_Pjt) | [LED点滅](https://docs.leafony.com/examples/beginner/avr-mcu/basic/blink/) |
| [Hello_World_Pjt](./avr/Hello_World_Pjt) | [AVR MCU：PlatformIOの設定](https://docs.leafony.com/environment/avr/platformio/) |
| [Human_Sensing_Pjt](./avr/Human_Sensing_Pjt) | — |
| [Illuminance_Meter_Pjt](./avr/Illuminance_Meter_Pjt) | [AVR MCU：PlatformIOの設定](https://docs.leafony.com/environment/avr/platformio/) |
| [LCD-SW_test_Pjt](./avr/LCD-SW_test_Pjt) | — |
| [Sound_Level_Meter_Pjt](./avr/Sound_Level_Meter_Pjt) | — |
| [Teleplot_Example_1](./avr/Teleplot_Example_1) | [AVR MCU：PlatformIOの設定](https://docs.leafony.com/environment/avr/platformio/) |
| [Thermo-Hygrometer_Pjt](./avr/Thermo-Hygrometer_Pjt) | [AVR MCU：PlatformIOの設定](https://docs.leafony.com/environment/avr/platformio/) |
| [toneMelody_Pjt](./avr/toneMelody_Pjt) | — |

### ESP32（AP02 ESP32 MCU）

| プロジェクト | 解説ページ |
| --- | --- |
| [ESP32_Accelerometer_Pjt](./esp32/ESP32_Accelerometer_Pjt) | [ESP32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/esp32/platformio/) |
| [ESP32_AV05_Solar_Example](./esp32/ESP32_AV05_Solar_Example) | — |
| [ESP32_Button.Pjt](./esp32/ESP32_Button.Pjt) | — |
| [ESP32_GoogleSheets-DHT22](./esp32/ESP32_GoogleSheets-DHT22) | [ESP32でGoogle スプレッドシートにセンサデータを記録・可視化する](https://docs.leafony.com/examples/advanced/esp32-mcu/esp32/esp32_googlesheets_1/) |
| [ESP32_GoogleSheets_4-Sensors](./esp32/ESP32_GoogleSheets_4-Sensors) | [ESP32でGoogle スプレッドシートにセンサデータを記録・可視化する](https://docs.leafony.com/examples/advanced/esp32-mcu/esp32/esp32_googlesheets_1/) |
| [ESP32_GoogleSheets_4-Sensors_solar](./esp32/ESP32_GoogleSheets_4-Sensors_solar) | — |
| [ESP32_Hello_World_Pjt](./esp32/ESP32_Hello_World_Pjt) | [ESP32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/esp32/platformio/) |
| [ESP32_Illuminance_Meter_Pjt](./esp32/ESP32_Illuminance_Meter_Pjt) | [ESP32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/esp32/platformio/) |
| [ESP32_Solar_3.2V](./esp32/ESP32_Solar_3.2V) | — |
| [ESP32_Teleplot_Example_1](./esp32/ESP32_Teleplot_Example_1) | [ESP32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/esp32/platformio/) |
| [ESP32_Thermo-Hygrometer_Pjt](./esp32/ESP32_Thermo-Hygrometer_Pjt) | [ESP32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/esp32/platformio/) |

### STM32（AP03 STM32 MCU）

| プロジェクト | 解説ページ |
| --- | --- |
| [STM32_4-Sensors_upload_tcp_Pjt](./stm32/STM32_4-Sensors_upload_tcp_Pjt) | — |
| [STM32_4-Sensors_upload_udp_Pjt](./stm32/STM32_4-Sensors_upload_udp_Pjt) | — |
| [STM32_Accelerometer_Pjt](./stm32/STM32_Accelerometer_Pjt) | — |
| [STM32_AV05_Solar_Example](./stm32/STM32_AV05_Solar_Example) | — |
| [STM32_Battery_Voltage_Pjt](./stm32/STM32_Battery_Voltage_Pjt) | — |
| [STM32_Blink_Pjt](./stm32/STM32_Blink_Pjt) | — |
| [STM32_CheckFirmwareVersion](./stm32/STM32_CheckFirmwareVersion) | [AC06 Wi-Fi Mary（生産終了）](https://docs.leafony.com/leaf/communication/ac06/) |
| [STM32_CPU_Frequency_Pjt](./stm32/STM32_CPU_Frequency_Pjt) | — |
| [STM32_GoogleSheetsLogger](./stm32/STM32_GoogleSheetsLogger) | [AC06 Wi-Fi Mary（生産終了）](https://docs.leafony.com/leaf/communication/ac06/) |
| [STM32_Hello_World_Pjt](./stm32/STM32_Hello_World_Pjt) | [STM32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/stm32/platformio/) |
| [STM32_Human_Sensing_Pjt](./stm32/STM32_Human_Sensing_Pjt) | — |
| [STM32_Illuminance_Meter_Pjt](./stm32/STM32_Illuminance_Meter_Pjt) | — |
| [STM32_LCD-SW_test_Pjt](./stm32/STM32_LCD-SW_test_Pjt) | — |
| [STM32_Logger_Beacon](./stm32/STM32_Logger_Beacon) | — |
| [STM32_LoRa_4-Sensors_Transmitter](./stm32/STM32_LoRa_4-Sensors_Transmitter) | [STM32 LoRa クイックスタート](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_tx_sensors/) |
| [STM32_LoRa_ATECC608A](./stm32/STM32_LoRa_ATECC608A) | [STM32 LoRa 署名付き通信](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_signed_communication/) |
| [STM32_LoRa_Receiver](./stm32/STM32_LoRa_Receiver) | [STM32 LoRa メッセージ通信](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_tx/)<br>[STM32 LoRa 受信機](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_rx/) |
| [STM32_LoRa_Receiver_LCD](./stm32/STM32_LoRa_Receiver_LCD) | [STM32 LoRa クイックスタート](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_tx_sensors/) |
| [STM32_LoRa_Transmitter](./stm32/STM32_LoRa_Transmitter) | [STM32 LoRa メッセージ通信](https://docs.leafony.com/examples/advanced/stm32-mcu/stm32/stm32_lora_tx/) |
| [STM32_Solar_3.2V](./stm32/STM32_Solar_3.2V) | — |
| [STM32_Sound_Level_Meter_Pjt](./stm32/STM32_Sound_Level_Meter_Pjt) | — |
| [STM32_Teleplot_Example_1](./stm32/STM32_Teleplot_Example_1) | [STM32 MCU：PlatformIOの設定](https://docs.leafony.com/environment/stm32/platformio/) |
| [STM32_Thermo-Hygrometer_Pjt](./stm32/STM32_Thermo-Hygrometer_Pjt) | — |
| [STM32_toneMelody_Pjt](./stm32/STM32_toneMelody_Pjt) | — |
| [STM32_WiFiPing](./stm32/STM32_WiFiPing) | — |

Arduino IDEで使う場合は [Sample-Sketches](https://github.com/leafony/Sample-Sketches) を参照してください。

## お問い合わせ

質問や不具合の報告は [Leafony Docsの質問フォーム](https://docs.leafony.com/questions/ask/) からお寄せください。
