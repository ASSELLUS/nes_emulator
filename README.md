# NesDroid (etapa 1)

Emulador de NES nativo para Android (Kotlin), escrito desde cero. Carga tu propio .nes desde el almacenamiento.

Incluye: CPU 6502, PPU por scanline, mappers 0/2/3/4 (MMC3, el de Super Mario Bros. 3),
controles tactiles y seleccion de ROM. Aun NO incluye: audio, guardado, mapper 1 (MMC1), opcodes no oficiales.

## Compilar
1. Abre la carpeta NesDroid en Android Studio (Koala o superior) y espera el sync.
2. Conecta tu telefono con depuracion USB (o usa un emulador) y pulsa Run.
   Para generar el APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
