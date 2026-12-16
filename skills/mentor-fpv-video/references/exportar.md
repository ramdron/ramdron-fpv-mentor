# Exportar y subir

## Ajustes de exportación

| Para | Resolución | Cuadros | Códec | Tasa de bits |
|---|---|---|---|---|
| YouTube horizontal | 4K (3840 × 2160) | Los de la grabación | H.264 o H.265 | 35 a 45 Mbps a 30 cuadros; **53 a 68 Mbps a 60** |
| YouTube 1440p | 2560 × 1440 | igual | H.264 | 16 Mbps a 30; 24 Mbps a 60 |
| YouTube 1080p | 1920 × 1080 | igual | H.264 | 8 Mbps a 30; 12 Mbps a 60 |
| Shorts, TikTok, reels | 1080 × 1920 | 30 o 60 | H.264 | 12 a 20 Mbps |

Las cifras de YouTube son las que recomienda en su página de ayuda («Configuración de codificación recomendada»), para video
normal (SDR). Audio AAC a 48 kHz. Formato MP4.

- **No cambies los cuadros:** si grabó a 60, exporta a 60. Mezclar 30 y 60 da tirones.
- Subir de más no ayuda: la red vuelve a comprimir. Subir de menos sí daña.

## «En mi celular se ve bien y subido se ve feo»

En orden de lo más común:

1. **Todavía se está procesando.** YouTube muestra primero la versión de baja calidad; la de 1080p o 4K puede tardar de minutos a
   horas. Esperar y revisar el engrane de calidad.
2. **La app está ahorrando datos.** Instagram: Configuración → Uso de datos y calidad del contenido multimedia → «Subir con la
   calidad más alta». TikTok: al publicar, Más opciones → «Subir en HD» o «Permitir cargas de alta calidad». Facebook: Configuración
   → Contenido multimedia → subir video en HD. Los nombres cambian con las versiones.
3. **Se mandó por WhatsApp** de la PC al celular: lo comprime. Pasarlo por cable, por la nube o como «documento».
4. **Se exportó en 1080p con poca tasa de bits.** El FPV tiene mucho movimiento y detalle (pasto, árboles), lo más difícil de
   comprimir. Exportar más alto.
5. **YouTube en 1080p:** es práctica muy extendida exportar y subir en **1440p o 4K**, aunque se haya grabado en 1080p, porque el
   video suele quedar mejor comprimido. YouTube no lo dice en su ayuda; es experiencia de creadores. Pruébalo con un video.
6. **Vertical recortado de más:** si se amplió mucho una toma de 1080p, ya salió borrosa del editor.

## Antes de subir

- Ver el archivo final completo: sin cuadros verdes, franjas, saltos ni audio cortado al final.
- Guardar la copia maestra de alta calidad; la que se sube puede ser otra.
- **Quitar metadatos:** un archivo original trae fecha, modelo de cámara y a veces ubicación. Un video exportado del editor casi
  siempre sale limpio; un recorte «sin recodificar» no. Detalle en `privacidad-permisos.md`.
- Nombre del archivo: el título, no «DJI_0042».

## Si usa ffmpeg (para quien ya lo conoce)

Con tarjeta NVIDIA, calidad alta para YouTube:

```
ffmpeg -i entrada.mp4 -c:v hevc_nvenc -preset p7 -rc vbr -cq 18 -b:v 0 -pix_fmt p010le -tag:v hvc1 -c:a aac -b:a 192k -map_metadata -1 salida.mp4
```

Para redes, en H.264: cambiar a `-c:v h264_nvenc -cq 17 -pix_fmt yuv420p -maxrate 25M -bufsize 50M`. Sin NVIDIA:
`-c:v libx264 -crf 18 -preset slow`. Vertical desde un 4:3 de 3840 × 2880: `-vf "crop=1620:2880,scale=1080:1920"`.
