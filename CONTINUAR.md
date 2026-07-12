# Continuar Miguel Music Assistant

## Estado actual

La aplicación independiente está compilada e instalada en:

`C:\Users\MIGUEL\AppData\Local\Programs\Miguel Music Assistant`

El código fuente está en:

`C:\Users\MIGUEL\Documents\MiguelMusicAssistant`

## Funciones terminadas

- Generador de acordes y melodías MIDI.
- Explorador, reproducción, afinación y exportación de samples.
- Perilla de cambio de tono y medidor de aguja.
- Efecto Bronco Max.
- Creador de acordes Bajoquinto normal y bronco.
- Secuenciador tipo Piano Roll de 8 pistas por 32 pasos.
- Loops de 8, 16 y 32 pasos.
- Bibliotecas locales de batería.
- Piano Bajo Sexto Bronco de 37 notas.
- Grabación, reproducción y exportación WAV.
- EQ de entrada y salida de 7 bandas por sección.
- Volumen y Bronco Max independientes por sección.
- Tema oscuro azul-violeta y paneles plegables.

## Carpetas importantes

- Tonos monofónicos:
  `C:\Users\MIGUEL\OneDrive2\Desktop\tonos`
- Motor de acordes:
  `C:\Users\MIGUEL\OneDrive2\Desktop\creador-acordes-bajoquinto`
- Piano Bronco:
  `C:\Users\MIGUEL\Documents\Miguel Music Assistant\Piano Bronco`
- Exportaciones:
  `C:\Users\MIGUEL\Documents\Miguel Music Assistant Exports`

## Para recompilar

```powershell
cmake --build build --config Release --parallel 4
```

Después, copiar el ejecutable de:

`build\MiguelMusicAssistant_artefacts\Release\Standalone\Miguel Music Assistant.exe`

a la carpeta de instalación indicada arriba.

## Próxima sesión

1. Abrir la aplicación y probar cada pestaña.
2. Verificar audio de las ocho pistas y el Piano Bronco.
3. Probar grabación y exportación de loops.
4. Ajustar diseño o procesamiento según los resultados.
