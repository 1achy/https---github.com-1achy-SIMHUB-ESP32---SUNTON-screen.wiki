Passaggi per aggiungere icone BMP ed effetti ombra:
Preparazione dei file BMP: Assicurati di avere i file BMP delle icone salvati nella cartella del tuo progetto Arduino. Ad esempio, icon1.bmp, icon2.bmp, etc.

Codice di esempio: Ecco come puoi aggiornare il codice per caricare icone BMP e aggiungere effetti ombra:


`#include <LovyanGFX.hpp>`
`#include <SD.h>`
`#include <SPI.h>`

`// Definisci una classe personalizzata per il tuo display`
`class LGFX : public lgfx::LGFX_Device`
`{`
  `lgfx::Panel_ST7789 _panel_instance;`
  `lgfx::Bus_SPI _bus_instance;`

  `lgfx::Light_PWM _light_instance;`
  `lgfx::Touch_XPT2046 _touch_instance;`

`public:`
  `LGFX(void)`
  `{`
    `{`
      `auto cfg = _bus_instance.config();`
      `cfg.spi_host = VSPI_HOST;`
      `cfg.spi_mode = 0;`
      `cfg.freq_write = 40000000;`
      `cfg.freq_read = 16000000;`
      `cfg.spi_3wire = false;`
      `cfg.use_lock = true;`
      `cfg.dma_channel = 1;`
      `cfg.pin_sclk = 18;`
      `cfg.pin_mosi = 23;`
      `cfg.pin_miso = 19;`
      `cfg.pin_dc = 16;`
      `_bus_instance.config(cfg);`
      `_panel_instance.setBus(&_bus_instance);`
    `}`

    `{`
      `auto cfg = _panel_instance.config();`
      `cfg.pin_cs = 5;`
      `cfg.pin_rst = 17;`
      `cfg.pin_busy = -1;`
      `cfg.memory_width = 240;`
      `cfg.memory_height = 320;`
      `cfg.panel_width = 240;`
      `cfg.panel_height = 320;`
      `cfg.offset_x = 0;`
      `cfg.offset_y = 0;`
      `cfg.offset_rotation = 0;`
      `cfg.dummy_read_pixel = 8;`
      `cfg.dummy_read_bits = 1;`
      `cfg.readable = true;`
      `cfg.invert = false;`
      `cfg.rgb_order = false;`
      `cfg.dlen_16bit = false;`
      `cfg.bus_shared = true;`
      `_panel_instance.config(cfg);`
    `}`

    `{`
      `auto cfg = _light_instance.config();`
      `cfg.pin_bl = 21;`
      `cfg.invert = false;`
      `cfg.freq = 44100;`
      `cfg.pwm_channel = 7;`
      `_light_instance.config(cfg);`
      `_panel_instance.setLight(&_light_instance);`
    `}`

    `setPanel(&_panel_instance);`
  `}`
`};`

`LGFX lcd;`

`void setup()`
`{`
  `lcd.init();`
  `lcd.setRotation(1); // Ruota lo schermo se necessario`

  `// Inizializza la scheda SD`
  `if (!SD.begin(5)) {`
    `Serial.println("SD Card initialization failed!");`
    `return;`
  `}`

  `// Disegna la grafica`
  `lcd.fillScreen(TFT_BLACK);`

  `// Disegna pulsanti con colori, effetti ombra e icone BMP`
  `drawButton(20, 20, 60, 60, "Desktop\nAudio", TFT_PURPLE, "/icon1.bmp");`
  `drawButton(100, 20, 60, 60, "Mic/Aux", TFT_RED, "/icon2.bmp");`
  `drawButton(180, 20, 60, 60, "Alert\nBox", TFT_ORANGE, "/icon3.bmp");`

  `drawButton(20, 100, 60, 60, "Starting", TFT_GREEN, "/icon4.bmp");`
  `drawButton(100, 100, 60, 60, "In-game", TFT_BLUE, "/icon5.bmp");`
  `drawButton(180, 100, 60, 60, "Offline", TFT_MAGENTA, "/icon6.bmp");`

  `drawButton(20, 180, 60, 60, "Webcam", TFT_CYAN, "/icon7.bmp");`
  `drawButton(100, 180, 60, 60, "Spotify\nVolume", TFT_YELLOW, "/icon8.bmp");`
  `drawButton(180, 180, 60, 60, "Change\nTrack", TFT_PINK, "/icon9.bmp");`

  `// Disegna manopole`
  `drawKnob(30, 270);`
  `drawKnob(90, 270);`
  `drawKnob(150, 270);`
  `drawKnob(210, 270);`
`}`

`void loop()`
`{`
`}`

`void drawButton(int x, int y, int w, int h, const char *label, uint16_t color, const char *iconPath)`
`{`
  `// Effetto ombra`
  `lcd.fillRoundRect(x + 5, y + 5, w, h, 10, TFT_DARKGREY);`

  `// Pulsante principale`
  `lcd.fillRoundRect(x, y, w, h, 10, color);`
  `lcd.drawRoundRect(x, y, w, h, 10, TFT_WHITE);`

  `// Carica e disegna l'icona BMP`
  `drawBmp(iconPath, x + 10, y + 10);`

  `// Testo del pulsante`
  `lcd.setTextColor(TFT_WHITE);`
  `lcd.setTextDatum(MC_DATUM);`
  `lcd.drawString(label, x + w / 2, y + h / 2 + 20);`
`}`

`void drawKnob(int x, int y)`
`{`
  `lcd.fillCircle(x, y, 10, TFT_WHITE);`
  `lcd.fillCircle(x, y, 7, TFT_BLACK);`
`}`

`void drawBmp(const char *filename, int16_t x, int16_t y) {`
  `File bmpFile;`
  `int bmpWidth, bmpHeight;   `
  `uint8_t bmpDepth;          `
  `uint32_t bmpImageoffset;   `
  `uint32_t rowSize;          `
  `uint8_t sdbuffer[3*20];    `
  `uint16_t lcdbuffer[20];    `
  `uint8_t buffidx = sizeof(sdbuffer); `
  `boolean goodBmp = false;   `
  `boolean flip    = true;    `
  `int w, h, row, col;`
  `uint8_t r, g, b;`
  `uint32_t pos = 0, startTime = millis();`
  `boolean first = true;`

  `if((x >= lcd.width()) || (y >= lcd.height())) return;`

  `bmpFile = SD.open(filename);`
  `if (!bmpFile) {`
    `Serial.print("File not found");`
    `return;`
  `}`

  `if(read16(bmpFile) == 0x4D42) {`
    `(void)read32(bmpFile);`
    `(void)read32(bmpFile);`
    `bmpImageoffset = read32(bmpFile);`
    `(void)read32(bmpFile);`
    `bmpWidth  = read32(bmpFile);`
    `bmpHeight = read32(bmpFile);`
    `if(read16(bmpFile) == 1) {`
      `bmpDepth = read16(bmpFile);`
      `if((bmpDepth == 24) && (read32(bmpFile) == 0)) {`
        `goodBmp = true;`
        `rowSize = (bmpWidth * 3 + 3) & ~3;`
        `if(bmpHeight < 0) {`
          `bmpHeight = -bmpHeight;`
          `flip      = false;`
        `}`

        `w = bmpWidth;`
        `h = bmpHeight;`
        `if((x+w-1) >= lcd.width())  w = lcd.width()  - x;`
        `if((y+h-1) >= lcd.height()) h = lcd.height() - y;`

        `lcd.startWrite();`
        `lcd.setAddrWindow(x, y, w, h);`
        `for (row=0; row<h; row++) {`
          `if(flip)`
            `pos = bmpImageoffset + (bmpHeight - 1 - row) * rowSize;`
          `else`
            `pos = bmpImageoffset + row * rowSize;`
          `if(bmpFile.position() != pos) {`
            `bmpFile.seek(pos);`
            `buffidx = sizeof(sdbuffer);`
          `}`

          `for (col=0; col<w; col++) {`
            `if (buffidx >= sizeof(sdbuffer)) {`
              `bmpFile.read(sdbuffer, sizeof(sdbuffer));`
              `buffidx = 0;`
            `}`

            `b = sdbuffer[buffidx++];`
            `g = sdbuffer[buffidx++];`
            `r = sdbuffer[buffidx++];`
            `lcdbuffer[col] = lcd.color565(r,g,b);`
          `}`
          `lcd.pushColors(lcdbuffer, w, first);`
          `first = false;`
        `}`
        `lcd.endWrite();`
      `}`
    `}`
  `}`

  `bmpFile.close();`
  `if(!goodBmp) Serial.println("BMP format not recognized.");`
`}`

`uint16_t read16(File &f) {`
  `uint16_t result;`
  `((uint8_t *)&result)[0] = f.read();`
  `((uint8_t *)&result)[1] = f.read();`
  `return result;`
`}`

`uint32_t read32(File &f) {`
  `uint32_t result;`
  `((uint8_t *)&result)[0] = f.read();`
  `((uint8_t *)&result)[1] = f.read();`
  `((uint8_t *)&result)[2] = f.read();`
  `((uint8_t *)&result)[3] = f.read();`
  `return result;`
`}`

Spiegazione:
Inizializzazione SD Card: Aggiungiamo l'inizializzazione della scheda SD nella funzione setup.
Effetti ombra: La funzione drawButton disegna un'ombra dietro ogni pulsante.
Icone BMP: La funzione drawBmp carica un'icona BMP dalla scheda SD e la disegna sul pulsante. Puoi sostituire i percorsi delle icone BMP con i tuoi file.
Funzioni helper read16 e read32: Queste funzioni leggono valori a 16 e 32 bit dai file BMP.
Nota:
Assicurati di avere i file BMP nella cartella principale della tua scheda SD e che la tua scheda SD sia formattata correttamente. Puoi sostituire le icone di esempio (/icon1.bmp, /icon2.bmp, ecc.) con le tue icone personalizzate.