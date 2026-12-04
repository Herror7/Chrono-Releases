# Chrono — versiones

Solo binarios firmados de **Chrono (by Herror)**, antes llamado Performance 404. Sin código fuente. La app descarga de aquí, comprueba la firma ECDSA de `latest.json` y siempre pide confirmación antes de instalar.

Última versión: [ver la release más reciente](https://github.com/Herror7/Performance404-releases/releases/latest).

## Qué es

Aplicación para Windows 11 x64 que ajusta el rendimiento del PC al jugar y lo mide, sin tocar nunca los archivos ni la memoria de los juegos (sin inyección, hooks ni parches de controlador). Interfaz WPF nativa y un supervisor aparte que aplica y restaura los cambios, guardando antes los valores originales y respetando los cambios externos.

- Biblioteca de juegos con perfiles; prioridad CPU, núcleos (CPU Sets/afinidad), EcoQoS y clase de prioridad GPU (WDDM) del proceso del juego. Estas opciones están disponibles también en juegos multijugador legítimos, incluido el ejecutable de League of Legends; nunca en anticheats.
- Reglas para aplicaciones que corren junto al juego (Chrome, Discord, clientes de Riot/LoL…): núcleos, prioridad «Por debajo de lo normal» y GPU secundaria Below Normal durante las partidas.
- Energía por grupo de aplicaciones; NVIDIA DRS por juego (energía, límite de FPS, baja latencia) con perfil privado; undervolt manual de la GPU sin overclock.
- Medición de partidas (FPS, 1 % y 0,1 % lows, P99, latencia Reflex, tirones, temperaturas), comparación A/B y overlay en una ventana aparte.

Los anticheats (Vanguard, BattlEye, EAC, Sentinel…) y sus componentes nunca se modifican. No se prometen ganancias de FPS ni compatibilidad certificada con ningún anticheat.

## Instalar

Descarga `Performance404-Setup-x.y.z.exe` (o el paquete ZIP) de la última release. El nombre del archivo conserva «Performance404» por compatibilidad; la aplicación instalada se llama Chrono y se ejecuta como `Chrono.exe`.

- Si actualizas a mano, cierra el panel y usa «Salir y solicitar restauración» en la bandeja antes.
- Desde 1.9.14 la app se ejecuta como `Chrono.exe`. Las versiones 1.9.13 o anteriores rechazan ese paquete desde su botón «Descargar e instalar»: actualiza esa vez con el instalador descargado de aquí.
