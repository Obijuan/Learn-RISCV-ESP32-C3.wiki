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

El software a instalar es el ESP-IDF: Está en este repositorio: https://github.com/espressif/esp-idf  

```
obijuan@Hoth:~/Bin/espc3$ git clone --recursive https://github.com/espressif/esp-idf.git
```

Para establecer el entorno para trabajar hay que ejecutar este comando:

```
. $HOME/Bin/espc3/esp-idf/export.sh
```

### Probando el hola mundo

Para probar el `hola mundo` hacemos lo siguiente

* Abrimos un terminal nuevo y ejecutamos:

```
. $HOME/Bin/espc3/esp-idf/export.sh
```

* Ahora nos vamos al directorio donde está el Hola mundo. Ya viene uno en el repositorio del esp-idf que hemos clonado:

```
obijuan@Hoth:~$ cd Bin/espc3/esp-idf/examples/get-started/hello_world/
obijuan@Hoth:~/Bin/espc3/esp-idf/examples/get-started/hello_world$
```
Configuramos el ejemplo para el `esp32c3`:

```
obijuan@Hoth:~/Bin/espc3/esp-idf/examples/get-started/hello_world$ idf.py set-target esp32c3
```

Ahora ya lo podemos compilar:

```
obijuan@Hoth:~/Bin/espc3/esp-idf/examples/get-started/hello_world$ idf.py build
```

Para flashear:

El dispositivo que aparece al conectar la placa es el `/dev/ttyUSB0`. Primero nos aseguramos que pertenecemos al grupo `dialout`. Si no es así nos agregamos:

```
sudo adduser obijuan dialout
```

(Y será necesario cerrar la sesión y volver a entrar)

Ahora flasheamos con este comando:

```
idf.py -p /dev/ttyUSB0 flash
```

Parece que por defecto detecta el puerto /dev/ttyUSB0

En mi caso concreto, aparece esto:

```
obijuan@Hoth:~/Bin/espc3/esp-idf/examples/get-started/hello_world$ idf.py flash
Executing action: flash
Serial port /dev/ttyUSB0
Connecting....
Detecting chip type... ESP32-C3
Running ninja in directory /home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build
Executing "ninja flash"...
[1/5] cd /home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build/esp-idf/esptool_py && /home/obijuan/.espressif/python_env/idf5.1_py3.10_env/bin/python /home/obijuan/Bin/espc3/esp-idf/components/partition_table/check_sizes.py --offset 0x8000 partition --type app /home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build/partition_table/partition-table.bin /home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build/hello_world.bin
hello_world.bin binary size 0x26860 bytes. Smallest app partition is 0x100000 bytes. 0xd97a0 bytes (85%) free.
[2/5] Performing build step for 'bootloader'
[1/1] cd /home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build/bootloader/esp-idf/esptool_py && /home/obijuan/.espressif/python_env/idf5.1_py3.10_env/bin/python /home/obijuan/Bin/espc3/esp-idf/components/partition_table/check_sizes.py --offset 0x8000 bootloader 0x0 /home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build/bootloader/bootloader.bin
Bootloader binary size 0x4ef0 bytes. 0x3110 bytes (38%) free.
[2/3] cd /home/obijuan/Bin/espc3/esp-idf/components/esptool_py && /usr/bin/cmake -D IDF_PATH=/home/obijuan/Bin/espc3/esp-idf -D "SERIAL_TOOL=/home/obijuan/.espressif/python_env/idf5.1_py3.10_env/bin/python;;/home/obijuan/Bin/espc3/esp-idf/components/esptool_py/esptool/esptool.py;--chip;esp32c3" -D "SERIAL_TOOL_ARGS=--before=default_reset;--after=hard_reset;write_flash;@flash_args" -D WORKING_DIRECTORY=/home/obijuan/Bin/espc3/esp-idf/examples/get-started/hello_world/build -P /home/obijuan/Bin/espc3/esp-idf/components/esptool_py/run_serial_tool.cmake
esptool esp32c3 -p /dev/ttyUSB0 -b 460800 --before=default_reset --after=hard_reset write_flash --flash_mode dio --flash_freq 80m --flash_size 2MB 0x0 bootloader/bootloader.bin 0x10000 hello_world.bin 0x8000 partition_table/partition-table.bin
esptool.py v4.3
Serial port /dev/ttyUSB0
Connecting....
Chip is ESP32-C3 (revision v0.3)
Features: WiFi, BLE
Crystal is 40MHz
MAC: f4:12:fa:17:8e:48
Uploading stub...
Running stub...
Stub running...
Changing baud rate to 460800
Changed.
Configuring flash size...
Flash will be erased from 0x00000000 to 0x00004fff...
Flash will be erased from 0x00010000 to 0x00036fff...
Flash will be erased from 0x00008000 to 0x00008fff...
Compressed 20208 bytes to 12399...
Writing at 0x00000000... (100 %)
Wrote 20208 bytes (12399 compressed) at 0x00000000 in 0.6 seconds (effective 264.3 kbit/s)...
Hash of data verified.
Compressed 157792 bytes to 85420...
Writing at 0x00010000... (16 %)
Writing at 0x00019d2d... (33 %)
Writing at 0x00020756... (50 %)
Writing at 0x00027726... (66 %)
Writing at 0x0002dec3... (83 %)
Writing at 0x00034fdc... (100 %)
Wrote 157792 bytes (85420 compressed) at 0x00010000 in 2.9 seconds (effective 428.4 kbit/s)...
Hash of data verified.
Compressed 3072 bytes to 103...
Writing at 0x00008000... (100 %)
Wrote 3072 bytes (103 compressed) at 0x00008000 in 0.1 seconds (effective 423.8 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting via RTS pin...
Done
obijuan@Hoth:~/Bin/espc3/esp-idf/examples/get-started/hello_world$ 
```


