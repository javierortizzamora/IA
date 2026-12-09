# Karina, Eurovisión 1971 («En un mundo nuevo») en 4K a 50 fps con IA 

Código de la remasterización de la actuación de Karina en Eurovisión 1971 (1440×1080, 50 fps) con Real-ESRGAN, restauración de caras con CodeFormer y RIFE, ejecutada en local sobre Apple Silicon, y scripts y datos de la evaluación.
Visita: [documentación oficial](https://ejemplo.com](https://javierortizzamora.es/restauracion-ia-karina-eurovision-1971)

El archivo `remaster_karina_1971.zip` está protegido con contraseña. Para obtenerla, escribe al autor: **javier.ortiz@ua.es**.

## Contenido
- `remaster4k.py`: proceso principal (modo caras, rampa de peso por tamaño de cara; `--recorte no` por defecto).
- `rife/`: interpolación 25 → 50 fps, acabado de color y audio.
- `karina_final_enfocado.command`: pipeline final (rampa 40-90, enfoque de luminancia, RIFE).
- `karina_antes_despues.command` y `karina_filtros.sh`: vídeos de antes y después (imagen partida y lado a lado).
- `karina_prueba_*.command`, `karina_rife_sin_suavizar.command`: pruebas de variantes.
- `estudio/`: scripts de medida y figuras, y `metricas.json` / `resumen.json` (48 fotogramas, uno cada 4 s).
- `informe_web/`: fuente del informe técnico (HTML y figuras).

No se incluye material audiovisual: los derechos pertenecen a sus titulares. Uso exclusivamente docente y de investigación, sin ánimo de lucro.

Los pesos de los modelos no se incluyen; se descargan de sus repositorios oficiales. Licencias: CodeFormer (S-Lab) solo para uso no comercial; Real-ESRGAN (BSD-3-Clause); RIFE (MIT).

## Página web y recorte (añadido)
`web_y_recorte_karina_1971.zip` (misma contraseña): `karina_recortar.command` (recorte con fundidos), `karina_web_videos.command` (vídeos de la página), `karina_antes_despues.command` y el código fuente de la página (`index.html`, `head.html`, `body.html`).

## Extras (diciembre de 2026)
`extras_karina_1971.zip` (misma contraseña): versiones finales de los scripts de recorte y rótulos, recuento de caras por tamaño (`recuento/`), Short vertical 9:16 con seguimiento horizontal y sin zoom (`short/`), miniaturas de YouTube y de Short (`miniaturas/`) y la fuente del informe PDF v3 con el esquema del umbral de caras (`informe_web/`).
