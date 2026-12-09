# serial_utils

Kurzaufrufe für Serial.print/println und eine einheitliche Startausgabe.
Nur ESP32 (Arduino-Framework, PlatformIO).

## Einbinden

In der platformio.ini:

    lib_deps =
      https://github.com/MoritzBrauner/serial_utils.git#v1.0.0

## Benutzen

    #include "serialUtils.h"

    void setup() {
      Serial.begin(115200);
      serial_utils::printHeader("Mein Programm");
      serial_utils::printSetupStart();
      // ...
      serial_utils::printSetupEnd();
    }

    void loop() {
      p("Millis: ");
      pl(millis());
    }

Mit -DSERIAL_UTILS_ENABLED=0 in build_flags sind p() und pl() abgeschaltet.
