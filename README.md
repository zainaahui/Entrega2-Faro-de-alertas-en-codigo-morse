# Faro de Alertas en Código Morse

Sistema interactivo físico basado en voz desarrollado para la **Entrega 2 de Diseño de Interfaces (Universidad Adolfo Ibáñez - UAI)**.

🌐 **Web Oficial / Panel Principal:** [zainaahui.github.io/Entrega2-Faro-de-alertas-en-codigo-morse](https://zainaahui.github.io/Entrega2-Faro-de-alertas-en-codigo-morse/)

---

## Descripción del Proyecto

El **Faro de Alertas en Código Morse** es un prototipo físico-digital interactivo que captura mensajes por voz desde una interfaz web y los envía mediante comunicación serial a una placa **Arduino Uno**, traduciendo el texto recibido a señales luminosas en código Morse a través de una tira de 8 LEDs NeoPixel en tono ámbar.

---

## Panel de Control e Interfaz

Desde el panel principal de la web puedes interactuar con el sistema completo:

* **Abrir Controlador de Voz (Interfaz Oficial):** Interfaz web que captura la voz, la convierte a texto y gestiona la comunicación serial con el Arduino.
* **Ver Estado del Sistema:** Monitoreo visual de conexión y transmisión hacia el microcontrolador.
* **Comunicación Serial:** `9600 baudios`, lectura delimitada por salto de línea (`\n`) con un máximo de `32` caracteres por mensaje.

---

## Hardware y Conexiones

* **Microcontrolador:** Arduino Uno
* **Actuador Luminoso:** Tira de 8 LEDs RGB direccionables (WS2812 / NeoPixel)
* **Color de Emisión:** Ámbar (`0xFFB400`, brillo configurado a `80/255`)

### Diagrama de Conexión

| Pin Tira LED (WS2812) | Pin Arduino Uno |
| :--- | :--- |
| `5V` | `5V` |
| `GND` | `GND` |
| `DIN` | `Pin Digital 4` |

---

## Firmware de Arduino (`faro.ino`)

### Requisitos
1. **Arduino IDE**
2. Librería **`Adafruit_NeoPixel`** instalada desde el Gestor de Librerías.

### Código Fuente

```cpp
/*
  Faro en Morse con tira de 8 LEDs (WS2812 / NeoPixel)
  Conexión: 5V -> 5V, GND -> GND, DIN -> pin 4
*/
#include <Adafruit_NeoPixel.h>

const byte PIN_LEDS = 4;
const byte CANTIDAD_LEDS = 8;
const byte BRILLO = 80;

Adafruit_NeoPixel tira(CANTIDAD_LEDS, PIN_LEDS, NEO_GRB + NEO_KHZ800);

const uint32_t COLOR_ENCENDIDO = 0xFFB400; // Ámbar
const unsigned int UNIDAD = 200; 
const unsigned int PUNTO = UNIDAD;
const unsigned int RAYA = 3 * UNIDAD;
const unsigned int PAUSA_SIMBOLO = UNIDAD;
const unsigned int PAUSA_LETRA = 2 * UNIDAD;
const unsigned int PAUSA_PALABRA = 4 * UNIDAD;
const byte MAX_TEXTO = 32;

const char* const MORSE[26] = {
  ".-", "-...", "-.-.", "-..", ".", "..-.", "--.", "....", "..", ".---",
  "-.-", ".-..", "--", "-.", "---", ".--.", "--.-", ".-.", "...", "-",
  "..-", "...-", ".--", "-..-", "-.--", "--.."
};

void encenderLeds(bool encendido) {
  tira.fill(encendido ? COLOR_ENCENDIDO : 0);
  tira.show();
}

void pulso(unsigned int duracion) {
  encenderLeds(true);
  delay(duracion);
  encenderLeds(false);
  delay(PAUSA_SIMBOLO);
}

void emitirLetra(char letra) {
  if (letra == ' ') { delay(PAUSA_PALABRA); return; }
  letra = toupper(letra);
  if (letra < 'A' || letra > 'Z') return;
  const char* codigo = MORSE[letra - 'A'];
  for (byte i = 0; codigo[i] != '\0'; i++) {
    pulso(codigo[i] == '.' ? PUNTO : RAYA);
  }
  delay(PAUSA_LETRA);
}

void emitirTexto(const char* texto) {
  for (byte i = 0; texto[i] != '\0'; i++) {
    emitirLetra(texto[i]);
  }
}

void setup() {
  tira.begin();
  tira.setBrightness(BRILLO);
  tira.clear();
  tira.show();
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
  Serial.setTimeout(100);
}

void loop() {
  char texto[MAX_TEXTO + 1];
  int largo = Serial.readBytesUntil('\n', texto, MAX_TEXTO);
  if (largo > 0) {
    texto[largo] = '\0';
    emitirTexto(texto);
  }
}
