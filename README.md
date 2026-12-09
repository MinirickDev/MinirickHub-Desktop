# MinirickHub Desktop — releases

Descarga el instalador desde la pestaña **Releases**. Este repositorio solo contiene binarios y notas; **el código fuente no se publica aquí**.

- Windows 10/11 x64.
- Instalador: minirick-setup-<version>.exe.
- Portable: MinirickHub-<version>.zip.
- Verifica el SHA-256 con SHA256SUMS.txt.
- La build no está firmada con Authenticode: Windows puede avisar. Usa **Más información → Ejecutar de todas formas** solo si confías en el archivo y el hash coincide.


## ¿Tu antivirus lo marca?

Es un **falso positivo** conocido: el overlay es externo y de solo lectura (no inyecta, no escribe memoria ajena, no persiste y no descarga payloads). Al no estar firmado con Authenticode, algunos motores heurísticos lo etiquetan como *Trojan*. Explicación técnica y cómo verificarlo: **[SECURITY.md](SECURITY.md)**.
