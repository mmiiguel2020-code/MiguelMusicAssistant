# Miguel Music Assistant

Aplicación independiente para composición y análisis de audio. No requiere ni
se integra con ninguna estación de trabajo de audio específica.

## Funciones

- Generador de acordes y melodías con previsualización.
- Exportación de secuencias MIDI a la carpeta Documentos.
- Explorador y reproductor de samples WAV, AIFF, FLAC, MP3 y OGG.
- Forma de onda y acceso rápido al archivo en el Explorador.
- Afinador de samples con medidor de aguja, nota, frecuencia y desviación en
  cents; perilla de ±12 semitonos, previsualización y exportación WAV afinada.
- Efecto **Bronco Max** regulable de 0–100 %: ataque de púa, cuerda doble con
  microdesafinación, microretardo y apagado seco, aplicado antes de escuchar
  o exportar el sample.
- Análisis básico de RMS, picos, clipping y correlación estéreo.
- Creador de 24 acordes de bajoquinto, con voicings normales y estilo bronco,
  integrado mediante el motor existente de síntesis monofónica.
- Carpeta de entrada WAV abierta desde la aplicación. El motor analiza
  automáticamente todas las grabaciones monofónicas nuevas que se añadan.
- Secuenciador tipo Piano Roll de 8 pistas y 32 pasos, loops de longitud
  seleccionable, bibliotecas de batería locales, mezcla por canal y exportación.
- Piano sampleado con 37 notas Bajo Sexto Bronco, grabación, reproducción y
  exportación de interpretaciones.
- EQ de entrada y salida de 7 bandas, volumen y Bronco Max independientes para
  Generador, Samples, Acordes, Ritmos y Piano.
- Interfaz oscura azul-violeta de alto contraste, organizada con paneles
  plegables para Ritmos, Piano y las etapas de ecualización.

## Requisitos para compilar en Windows

1. Visual Studio 2022 o posterior con **Desarrollo para el escritorio con C++**.
2. Git y CMake.
3. Para regenerar acordes de bajoquinto: Python 3.12 con NumPy, SoundFile,
   librosa y SciPy. La reproducción de acordes existentes no requiere Python.

JUCE 8.0.14 se descarga automáticamente al configurar el proyecto. Antes de
distribuir el producto, revisa la licencia de JUCE (AGPLv3 o licencia comercial).

## Compilar

```powershell
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

El ejecutable se genera en:

```text
build\MiguelMusicAssistant_artefacts\Release\Standalone\Miguel Music Assistant.exe
```

La instalación local utilizada está en:

```text
%LOCALAPPDATA%\Programs\Miguel Music Assistant
```

## Próximas fases

- Generador de bajo y batería por género.
- Inversiones y *voice leading* configurables.
- Detección de BPM, duplicados y etiquetas de samples.
- FFT, detección de resonancias y comparación con referencia.
