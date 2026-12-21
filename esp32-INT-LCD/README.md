# ESP32 · Interrupción de botón y pantalla LCD I²C

Un botón alterna entre un contador, el tiempo de actividad y la lectura de un potenciómetro. La interrupción activa una bandera y el bucle principal actualiza la pantalla.

| Elemento | Configuración del ejemplo |
| --- | --- |
| Botón | GPIO 18, resistencia pull-up interna, flanco de bajada |
| Potenciómetro | GPIO 35, 3,3 V y GND |
| LCD 16×2 | Dirección 0x27, SDA 21 y SCL 22 |

Abre esta carpeta en PlatformIO y compila el [programa](src/esp32-ntp-clock.ino) con `pio run`. Inicia Wokwi. Pulsa el botón tres veces y confirma que vuelve al modo inicial. En el tercer modo, gira el potenciómetro y comprueba que cambien la lectura y el porcentaje.

La tensión mostrada es una estimación lineal. Para un montaje físico verifica que los niveles de I²C sean compatibles con 3,3 V. Usa adaptación de nivel si el módulo eleva las líneas a 5 V.
