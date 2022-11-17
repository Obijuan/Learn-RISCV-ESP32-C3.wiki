# Log

## Jueves, 17-Nov-2022

Acabo de recibir el libro "RISC-V assembly Languaje Programming" y la placa ESP32-C3 (ESP32-C3-DevKitM-1) que compré en Elektor en este enlace: https://www.elektor.com/risc-v-assembly-language-programming-using-esp32-c3-and-qemu

Estos son algunos enlaces útiles:

* **Manual de usuario**: https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/hw-reference/esp32c3/user-guide-devkitm-1.html
* **Datasheet** de ESP32-C3-Mini-1: https://www.espressif.com/sites/default/files/documentation/esp32-c3-mini-1_datasheet_en.pdf
* **Manual técnico** (Descripción de recursos): https://www.espressif.com/sites/default/files/documentation/esp32-c3_technical_reference_manual_en.pdf
* **Resto de documentos técnicos**: https://www.espressif.com/en/support/documents/technical-documents

La placa que tengo es la `ESP32-C3-DevKitM-1` que lleva el chip `ESP32-C3-Min-1` de espressif

### Primeras pruebas
Lo he conectado tal cual viene, sin tocar nada. Se enciende un led Rojo, y el led RGB está en color azul claro

En el USB aparece el siguiente dispositivo:

```
$ lsusb
[...]
Bus 001 Device 008: ID 10c4:ea60 Silicon Labs CP210x UART Bridge
[...]
```

### Instalando el software

Voy a seguir los pasos descritos en el capítulo 2 del libro para instalar las herramientas

La página de Espressif con la documentación para empezar es esta:

https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/get-started/index.html

En el libro hacen la instalación manual, que es la que voy a seguir de momento. Pero aquí se encuentra información para usar VSCOD: https://github.com/espressif/vscode-esp-idf-extension/blob/master/docs/tutorial/install.md  

Estas son las dependencias a instalar en Ubuntu:  

```
sudo apt-get install git wget flex bison gperf python3 python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
```

