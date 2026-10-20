> El motor en Go (.seb/cmd/seb/main.go) gestiona la base de datos SQLite (.seb/seb-audit.db), la numeración de specs, el registro de métricas/costos y la ejecución determinista de *_verificador.md.

```.seb/cmd/seb/main.go```

Este archivo único implementa:
1. `seb init`: Crea las carpetas del harness, inicializa .seb/seb-audit.db con modo WAL e índices de alto rendimiento.
2. `seb spec-next <tarea>`: Reserva atómicamente el ID secuencial (001, 002...) en SQLite y devuelve la ruta specs/<001>_<tarea>_spec.md.
3. `seb plan-lock <tarea>`: Calcula y guarda en SQLite el hash SHA-256 de specs/<NNN>_<tarea>_spec.md y specs/<tarea>_verificador.md para sellar el contrato antes de que el agente implementador toque el código.
4. `seb verify <tarea>`: 
* Anti-Tampering (Anti-Reward-Hacking): Verifica primero que los hashes SHA-256 de la spec y del verificador no hayan sido alterados durante la implementación.
* Ejecución Determinista con Timeout: Parsea la tabla Markdown o bloques etiquetados en specs/<tarea>_verificador.md, ejecuta cada comando con context.WithTimeout, registra la evidencia en SQLite y devuelve un resumen compacto (truncando salidas masivas para proteger la ventana de contexto del agente).
5. `seb guard <role> <action> <target_path>`: Comando rrápido (<1ms) que invocara desde los hooks de Antigravity/Pi y Git para hacer cumplir la matriz de Menor Privilegio.
6. `seb audit log` y `seb audit report`: Registra cada acción/tool con latencia, tokens de entrada/salida y costo en USD, e imprime el informe por tarea o sesión.