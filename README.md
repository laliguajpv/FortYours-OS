# FortYours OS

Sistema operativo de escritorio de AJVALENZ basado en ReactOS. Beta gratuita en desarrollo activo.

## Beta 1.93-r17

Descarga las ISO y sus paquetes de fuentes correspondientes en la [publicación 1.93-r17](https://github.com/laliguajpv/FortYours-OS/releases/tag/v1.93-r17). También puedes elegir tu edición en la [página oficial](https://ajvalenz.cl/os/).

| Edición | Validado en VirtualBox |
| --- | --- |
| AMD64 UEFI | Arranque Live al escritorio con 1.024 y 1.536 MiB. Instalación permanente UEFI/GPT pendiente. |
| BIOS heredada x86 | Arranque Live e instalación en un disco virtual, con arranque sin DVD y persistencia tras reiniciar. |

Usa un disco virtual desechable para instalar la edición BIOS. La compatibilidad con USB, hardware físico y uso diario sigue en evaluación.

## Fuentes y licencias

- El ZIP AMD64 incluye el Shell y el árbol fuente de ReactOS modificado. La edición BIOS se distribuye con el ZIP del Shell y el ZIP de la base ReactOS 0.4.16.
- Cada ZIP de FortYours incluye instrucciones de compilación. Compara las descargas con el [manifiesto SHA-256](SHA256SUMS_1_93_R17.txt).
- Consulta [COPYING](COPYING), [licencias y fuentes BIOS](LICENCIAS_Y_FUENTES.TXT), [licencias y fuentes AMD64](LICENCIAS_Y_FUENTES_AMD64.TXT), [inventario de componentes](SBOM_FORTYOURS_1_93.md) y [procedencia del arte](ORIGEN_ICONOS_Y_ARTE.md).
- Consulta [SECURITY.md](SECURITY.md) para reportar problemas de seguridad.
