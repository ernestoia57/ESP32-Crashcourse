# ESP32 · Control de un LED RGB mediante ADC y PWM

Cada potenciómetro ajusta el brillo de un canal. El programa convierte una lectura de 12 bits (0–4095) en un ciclo de trabajo de 8 bits (0–255) a 5 kHz.

| Canal | Entrada ADC | Salida PWM |
| --- | --- | --- |
| Rojo | GPIO 34 | GPIO 25 |
| Verde | GPIO 35 | GPIO 26 |
| Azul | GPIO 32 | GPIO 27 |

El diagrama usa un LED RGB de cátodo común a tierra y una resistencia de 330 Ω por canal. Los potenciómetros se alimentan a 3,3 V.

## Prueba en Wokwi

1. Abre esta carpeta en PlatformIO. El [programa](src/esp32-ntp-clock.ino) conserva el nombre del ejemplo original. Usa la API LEDC de Arduino-ESP32 2.x.
2. Compila con `pio run` y abre la simulación de Wokwi en VS Code.
3. Abre el monitor a 115200 baudios y mueve un potenciómetro por vez. Comprueba que solo cambien el valor PWM y el color correspondientes.
4. Con los tres canales al mínimo, el LED debe apagarse. Al máximo, debe verse blanco.
