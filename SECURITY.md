# Falsos positivos de antivirus

**TL;DR** — MinirickHub Desktop es un overlay **externo y de solo lectura**. Si VirusTotal marca el `.exe` como *Trojan*, es una **heurística**, no una infección: el binario no inyecta, no escribe memoria ajena, no persiste y no descarga payloads. Aquí está el porqué y cómo comprobarlo.

---

## Qué hace el binario

| Acción | Para qué |
|---|---|
| `ReadProcessMemory` | Leer posiciones del juego y dibujar el ESP (solo lectura). |
| `WinHttp` | Validar la licencia y buscar actualizaciones en `minirick.uk`. |
| `CryptProtectData` (DPAPI) | Guardar el token de sesión cifrado en tu equipo. |
| `CreateProcess` / `ShellExecute` | Abrir los HUD hijos y los enlaces del launcher. |

Nada más. Es el perfil normal de un overlay con licencia.

## Por qué 6 motores lo marcan como "Trojan"

No es una función concreta: es **la combinación**.

| Señal | Efecto en los motores |
|---|---|
| Sin firma Authenticode | El factor nº1. Un binario desconocido y sin firmar pierde reputación al instante. |
| Hash nuevo / pocas descargas | Los motores ML marcan "desconocido" como sospechoso por defecto. |
| `ReadProcessMemory` + red + DPAPI + `CreateProcess` juntos | Es el patrón de forma de un *infostealer*. El ML no distingue intención. |
| Instalador sin firmar + auto-actualización | Perfil de *dropper/updater*. |
| Launcher sin recursos de versión | Sube la puntuación heurística. |
| Contexto "overlay de juego" | Etiquetas genéricas tipo `HackTool` / `PUA` / `Trojan.Generic`. |

Con ~6 detecciones de ~70 motores, casi todas genéricas o de ML, el patrón es claro: **falso positivo**, no código malicioso.

## Lo que **no** hace

- ❌ No inyecta código: sin `CreateRemoteThread`, `VirtualAllocEx`, `SetWindowsHookEx`.
- ❌ No escribe memoria ajena: sin `WriteProcessMemory`.
- ❌ No persiste: sin claves `Run`, tareas programadas ni servicios.
- ❌ No se empaqueta ni ofusca: sin UPX ni secciones raras.
- ❌ No captura teclado ni credenciales: solo lee sus propios hotkeys.
- ❌ No contacta con terceros: solo `minirick.uk` (licencia y updates firmados con EdDSA).

## Verifícalo tú mismo

```powershell
# 1. El hash debe coincidir con SHA256SUMS.txt
Get-FileHash .\minirick-setup-0.3.3.exe -Algorithm SHA256

# 2. Sin escritura de memoria ni inyección
dumpbin /imports .\robloxhud.exe | Select-String "ReadProcessMemory|WriteProcessMemory|CreateRemoteThread|VirtualAllocEx"

# 3. Solo habla con minirick.uk
Select-String -Path .\robloxhud.exe -Pattern "https?://" -Encoding Byte
```

Si el hash coincide y no aparece ninguna llamada de escritura/inyección, el archivo es el nuestro.

## Qué estamos haciendo

1. **Firmar** los `.exe` y el instalador con un certificado de code signing.
2. Añadir **recursos de versión** al launcher.
3. Reportar los falsos positivos a los motores concretos con hash, código y explicación.
4. Publicar **SHA-256 y builds reproducibles** en cada release.
5. **Nunca** ofuscar ni empaquetar: empeora el score.

## Reportar un falso positivo

Si tu antivirus sigue marcándolo, abre un issue con:

- Motor y versión (p. ej. *Fortinet 6.x*).
- Nombre exacto de la detección (p. ej. `Wacatac.B!ml`).
- SHA-256 del archivo y enlace de VirusTotal.

Lo revisamos y lo añadimos al reporte del fabricante.
