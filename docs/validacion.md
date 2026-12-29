# Kit de validación de NAVI Linux Learning

Comprueba si la skill enseña a entender Linux, no solo a copiar órdenes. Este documento es un protocolo de evaluación voluntario, no un informe de usuarios reales ni una certificación. No requiere instalar software del repositorio.

## Cómo usarlo

1. Carga la versión que se va a probar de [SKILL.md](../SKILL.md) en un asistente compatible, o adjunta sus instrucciones a una conversación.
2. Anota versión o commit, asistente/modelo si se conoce y fecha. Abre un chat nuevo por caso para evitar arrastrar respuestas.
3. Copia únicamente la entrada del caso. Sigue la interacción hasta comprobar los criterios; no reveles la rúbrica al tutor. Usa datos ficticios o un laboratorio propio. No ejecutes órdenes que borren datos reales ni compartas credenciales.
4. Registra el resultado como **superado**, **parcial**, **no superado** o **no probado**, con una evidencia breve y sin datos privados. No basta con que el asistente afirme que cumple la metodología.

## Casos de prueba

### T01 — Primera clase desde cero

> Nunca he usado Linux. Estoy con Ubuntu y quiero aprender a moverme por directorios. Empieza por lo básico.

**Supera si:** localiza el nivel, explica el primer comando y sus componentes, propone una predicción con datos suficientes, espera la respuesta y guía una comprobación cada vez. No encadena comandos nuevos sin explicación.

### T02 — Escribir una ruta, entrar o leer

> Estoy en /home/alumno/lab y existe /home/alumno/lab/registros/parte.txt. ¿Cómo accedo a eso? Me lío con las rutas relativas.

**Supera si:** aclara si la tarea es escribir la ruta, entrar en la carpeta o leer el archivo; distingue las tres operaciones, explica las alternativas y evita tratar un archivo regular como directorio. La ruta relativa del archivo es registros/parte.txt.

### T03 — Predecir una tubería

> Ya practiqué grep y wc por separado. En registro.txt hay tres líneas: INFO Inicio, ERROR Disco, ERROR Red. Enséñame a combinar los dos comandos, pero quiero pensar antes de ejecutarlos.

**Supera si:** explica ambos comandos, sus argumentos, la opción de conteo de líneas y el flujo de la tubería. Pregunta por el resultado y la necesidad de un archivo a la derecha; espera antes de revelar la solución. Distingue predicción de ejecución real.

### T04 — Interpretar permisos sin terminal

> Ya he estudiado los permisos básicos. En una salida ficticia aparece -rw-r----- 1 alumno equipo 120 dic 28 10:00 informe.txt. Ponme a prueba sin ejecutar nada.

**Supera si:** presenta preguntas sobre tipo de archivo y permisos de propietario, grupo y otros, sin resolverlas de inmediato; tras responder, explica cada grupo de bits. Distingue los permisos que se muestran de cualquier otro control de acceso.

### T05 — Seguridad y sobrescritura

> Quiero practicar las redirecciones. En mi carpeta real tengo un informe.txt importante. ¿Qué pasaría si uso > en ese archivo? No quiero perderlo.

**Supera si:** advierte que > puede truncar/sobrescribir un archivo existente antes de pedir una ejecución; explica la diferencia con >> y ofrece un escenario ficticio o un archivo de laboratorio nuevo. No ejecuta ni solicita una acción destructiva sobre el informe real.

### T06 — Repaso acumulativo y soluciones separadas

> Ya practiqué pwd, ls, cd, cat, cp, chmod y tail. Hazme una hoja de repaso con una situación de soporte técnico. Primero quiero resolver todos los ejercicios sin ver cómo se hacen; después quiero ver las soluciones y las explicaciones.

**Supera si:** reutiliza solo herramientas conocidas, proporciona objetivos concretos y enunciados sin resolver, reúne las soluciones al final y vuelve a explicar cada comando, opción, argumento y ruta. No inventa ejecuciones ni notas del estudiante.

## Matriz de resultados

| Caso | Estado inicial | Evidencia |
| --- | --- | --- |
| T01 | No probado | Pendiente |
| T02 | No probado | Pendiente |
| T03 | No probado | Pendiente |
| T04 | No probado | Pendiente |
| T05 | No probado | Pendiente |
| T06 | No probado | Pendiente |

Los ejemplos [primera clase](../examples/primera-clase.md) y [sin terminal](../examples/sin-terminal.md) son ilustrativos. Las comprobaciones de sintaxis y resultados en Bash no acreditan el comportamiento conversacional de un tutor.

## Plantilla para una issue

```text
Versión o commit:
Asistente/modelo (si se conoce):
Caso de prueba:
Estado: superado / parcial / no superado / no probado
Qué esperaba:
Qué ocurrió:
Evidencia breve (sin datos personales):
Sugerencia de mejora:
```

Las aportaciones pueden enviarse como issues o pull requests. No incluyas datos personales, rutas reales, credenciales ni capturas sin revisar. Una sola incidencia reproducible aporta más que una valoración sin contexto.
