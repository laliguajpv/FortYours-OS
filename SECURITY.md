# Política de Seguridad — FortYours OS (AJVALENZ Sistemas Computacionales)

**Responsable del proyecto:** José Antonio Pérez Valenzuela  
**Marca:** AJVALENZ Sistemas Computacionales (`www.ajvalenz.cl`)  
**Alcance vigente:** FortYours OS 1.93 (ediciones BIOS x86 y UEFI AMD64 x64)

---

## 1. Reporte Responsable de Vulnerabilidades

Si descubres una vulnerabilidad de seguridad en el shell de FortYours OS, Antivirus Shield Pro, Firewall/Bloqueador DNS, Suite Office Pro, PDF Studio Pro o en la cadena de empaquetado de las ISO:

1. **No publiques detalles explotables** antes de la verificación y mitigación.
2. Envía un reporte técnico reproducible a través del canal oficial del proyecto (`www.ajvalenz.cl` / correo de seguridad del director del proyecto) incluyendo:
   - Edición y arquitectura (`BIOS x86` o `UEFI x64`) y hash **SHA-256** de la ISO probada.
   - Pasos exactos de reproducción, archivos de prueba benignos (p. ej. EICAR) y evidencias (capturas, logs, `.pcap`).
   - Severidad estimada según nuestra escala (`S1` crítico, `S2` alto, `S3` medio, `S4` bajo).
3. **Compromiso de respuesta:** acuse de recibo inicial y clasificación en 72 horas; mitigación priorizada para hallazgos `S1` (fuga de IP/DNS, *fail-open*, escalada de privilegios, corrupción de cuarentena) y `S2` antes de cualquier publicación beta/estable.

---

## 2. Alcance Honesto de Seguridad (Estado 1.93)

- **Antivirus Shield Pro:** motor nativo SHA-256 streaming por bloques (FIPS 180-4), firmas YARA/EICAR, inspección de contenedores ZIP/ZIP anidados (`STORED`) con clasificación explícita `2` (`Análisis Parcial`) para entradas comprimidas `DEFLATE` o archivos mayores al límite de lectura, heurística PE/RWX/entropía con guardas anti-desbordamiento, exclusiones con frontera estricta de componente (`AV-08`), log de auditoría acotado estrictamente a `<= 64 KiB` previo a escritura (`AV-22`), verificación de integridad FIM y cuarentena transaccional cifrada `.ajq`/`.meta` (el archivo original nunca se elimina si `.meta` no está verificado en disco) con cotejo SHA-256 obligatorio antes de borrar el respaldo.
- **Firewall y Bloqueador DNS:** filtrado real mediante `%SystemRoot%\system32\drivers\etc\hosts` (persistente tras reinicio en instalaciones en disco duro) y telemetría de sockets TCP/UDP (`iphlpapi.dll`). No anuncia filtrado de paquetes kernel ni bloqueo DoH/DoT hasta contar con driver WFP/NDIS verificado.
- **Tor integrado (`0.4.9.17`) y Puente de Compatibilidad Vista+/UCRT (AMD64):** binario oficial del Tor Project Expert Bundle `16.0.3` (`tor.exe`, `geoip`, `geoip6`) y `torrc` endurecido (`SocksPort 127.0.0.1:9050` con aislamiento de flujos, `ControlPort 127.0.0.1:9051`, `CookieAuthentication 1`, `ClientOnly 1`, `AvoidDiskWrites 1`, `SafeLogging 1`, validado con `tor.exe --verify-config`) empaquetados en `%SystemRoot%\system32\` (Live y `reactos.cab`) con inicio bajo demanda desde la barra superior (`Tor: Listo` / `Tor: Activo` / `Tor: Sin bin`). En **UEFI AMD64 x64**, el puente Vista+/UCRT (`SRWLock`, `ConditionVariable`, `GetTickCount64`, `if_nametoindex` real y 15 forwarders `api-ms-win-crt-*` -> `ucrtbase.dll`) permite la **ejecución real y completa de `tor.exe 0.4.9.17`** en vivo (descarga verificada de consenso `3.43 MB`, microdescriptores `4.88 MB` y `control_auth_cookie` de `32 B`). En **BIOS x86** (`ReactOS 0.4.16-i386` precompilado), el demonio oficial `0.4.9.17` sigue limitado por el ABI `NT 5.2` hasta portar el puente a `i386`. Nunca se promete *"anonimato total"*.
- **Licencias y fuentes:** todo derivado de ReactOS se distribuye con su paquete de fuentes GPLv2 correspondiente (incluyendo los scripts del puente UCRT y el archivo `COPYING`) y hashes SHA-256 públicos en `SBOM_FORTYOURS_1_93.md`, detallando por componente las licencias de terceros (Tor `0.4.9.17` BSD-3-Clause, OpenSSL `3.5.9` Apache-2.0, Libevent `2.1.13` BSD-3-Clause, Zlib `1.4` y GeoIP IPFire CC BY-SA 4.0).
