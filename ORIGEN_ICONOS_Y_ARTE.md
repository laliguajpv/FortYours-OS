# Origen, Procedencia y Licencias de Iconos y Arte — FortYours OS 1.93

**Autor / Director:** José Antonio Pérez Valenzuela — AJVALENZ Sistemas Computacionales (`www.ajvalenz.cl`)  
**Fecha de actualización:** 26 de noviembre de 2026 (America/Santiago)

## 1. Política de Identidad Propia
FortYours OS utiliza recursos gráficos creados para el proyecto (dibujo procedural GDI Win32 en `prototipo/shell/src/brand_style.c` y fondos propios en `salida/user_wallpaper_clean.bmp`). No se extraen ni copian iconos, fuentes, fondos ni recursos binarios propietarios de Apple Inc. ni de Microsoft Corporation.

## 2. Registro de Recursos Gráficos en la Barra de Aplicaciones FortYours

| Recurso | Archivo fuente | Autor / Origen | Licencia | Notas de Auditoría (26 nov 2026) |
|---|---|---|---|---|
| **Emblema Cubo Isométrico 3D AJVALENZ** | `prototipo/shell/src/brand_style.c` (`aj_brand_draw_isometric_cube_3d`) | Dibujo vectorial GDI original del proyecto | AJVALENZ / GPLv2 | Usado en barra superior, Acerca de, Shield Pro y Firewall |
| **Icono Explorador de Archivos** | `prototipo/shell/src/brand_style.c` (`AJ_SQUIRCLE_FINDER`) | Dibujo procedural GDI original del proyecto | AJVALENZ / GPLv2 | **Sustituido el 26-nov-2026:** reemplazado el rostro azul anterior por carpeta geométrica azul/dorada propia de AJVALENZ sin similitud con Finder |
| **Iconos Calc Pro y Slides Pro** | `prototipo/shell/src/brand_style.c` (`AJ_SQUIRCLE_CALC_PRO`, `AJ_SQUIRCLE_SLIDES_PRO`) | Dibujo procedural GDI original del proyecto | AJVALENZ / GPLv2 | Tarjetas 3D geométricas propias |
| **Cinta Deslizante 3D Cover-Flow (1.93-r5)** | `prototipo/shell/src/brand_style.c` + `brand_logo_data.h` + `main.c` | Riel curvo luminoso de cristal cian-dorado + **12 iconos 3D HD originales de `64×64` ARGB** (supermuestreo 4× Lanczos, reflejo especular invertido, muestreo bilineal, píldora flotante y deslizamiento 60 FPS con `0%` CPU en reposo) | AJVALENZ / GPLv2 | **Rediseño 1.93-r5:** 100% original AJVALENZ; cero símbolos de terceros (sin «X» de Excel, sin trébol de Adobe, sin rostro «Finder» ni barra blanca de terceros) |
| **Resto de iconos de la Barra Orbital** | `prototipo/shell/src/brand_style.c` + `brand_logo_data.h` | Arte procedural / bitmap generado en el proyecto | AJVALENZ / GPLv2 | Terminología oficial en interfaz y documentación: **Barra Orbital FortYours** y **Archivos FortYours** |
| **Fondo de pantalla oficial** | `salida/user_wallpaper_clean.bmp` (`fortyours_wallpaper.bmp`) | Imagen provista por el director para el proyecto | Uso autorizado AJVALENZ | Integrado en Live y `reactos.cab` |
| **Logos de arranque e instalador** | `prototipo/shell/scripts/rebrand_pe_resources_190.py`, `191.py` | Generados con PIL a partir del logotipo corporativo AJVALENZ | AJVALENZ / GPLv2 | Aplicados a `ntoskrnl.exe`, `syssetup.dll`, `userinit.exe`, `rosbrand.dll` |
