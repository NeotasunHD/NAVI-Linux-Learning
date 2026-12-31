# NAVI Linux Learning

Aprende Linux desde cero con una [skill de tutoría en español](SKILL.md) y laboratorios que puedes usar por tu cuenta. Pensado para principiantes y estudiantes de ASIR (Administración de Sistemas Informáticos en Red).

## Últimas novedades

**v1.3 — Interactive Labs** · 31 de diciembre de 2026

Estrenamos el [laboratorio de permisos Linux](#laboratorio-de-permisos-linux). Prueba quién puede leer un informe al cambiar un solo dígito, practica con ocho retos y consulta la explicación de cada respuesta. Si ya usas la skill v1.2, puedes seguir con ella sin reinstalar nada.

[Descargas y notas de versión](https://github.com/NeotasunHD/NAVI-Linux-Learning/releases) · [Historial de cambios](CHANGELOG.md) · [Próximos laboratorios](#próximos-laboratorios)

## Laboratorio de permisos Linux

**[Abrir el archivo del simulador en GitHub](labs/permisos-linux.html)**

Pulsa **Download raw file** (icono de descarga junto a **Raw**), guarda `permisos-linux.html` y abre el archivo descargado en tu navegador. Funciona sin conexión, sin instalar Linux y sin necesidad de usar la skill. Los comandos se simulan y los archivos de ejemplo son ficticios.

**Primer reto:** un informe tiene permisos `640`. ¿Quién gana acceso al pasar a `644`?

1. En **Ver permisos de**, elige **Otros** y comprueba si pueden leer el informe.
2. En **chmod simbólico**, deja seleccionado `o+r` y pulsa **Simular cambio**. Compara el resultado con tu predicción.
3. Cambia de **Archivo** a **Carpeta** para ver qué significa `x` en cada caso. Después prueba los **8 retos** con explicaciones o consulta la **Chuleta**.

El simulador cubre los permisos básicos de propietario, grupo y otros. El acceso efectivo también puede depender de los permisos de las carpetas de la ruta, de las listas de control de acceso (ACL) y de otras restricciones del sistema.

## Próximos laboratorios

Estas son propuestas abiertas, todavía sin fecha de publicación.

- **Usuarios y grupos.** Decidir qué usuarios necesitan pertenecer a un grupo para compartir archivos.
- **Procesos y servicios.** Interpretar el consumo de recursos y el estado de un servicio.
- **Redes.** Leer una configuración IP e identificar problemas de conectividad en una red simulada.
- **Bash.** Predecir el resultado de variables, condiciones y bucles antes de ejecutar un script.

[Propón un ejercicio o cuéntanos qué mejorarías](https://github.com/NeotasunHD/NAVI-Linux-Learning/issues/new). Si has encontrado un error, indica los pasos, el resultado esperado y el que obtuviste. Evita compartir datos personales.

## Qué aporta

- **Explicación explícita de comandos:** sintaxis, argumentos, opciones, significado y resultado esperado, incluso si ya se han estudiado.
- **Predicción e interpretación sin terminal:** anticipar el efecto de un comando y razonar sobre salidas simuladas antes de comprobarlo en un laboratorio.
- **Práctica guiada:** una operación o concepto cada vez, comprobando resultados antes de avanzar.
- **Técnica de arrastre:** recuperación activa y repaso acumulativo al inicio, durante y al cierre de cada sesión.
- **Correcciones razonadas:** distingue errores de sintaxis, concepto y resultados no verificados.
- **Evaluación:** exámenes del contenido realmente enseñado y ejercicios con soluciones separadas.
- **Seguridad:** laboratorios propios y advertencias antes de cambios destructivos.

## Cómo empezar

1. Abre [SKILL.md](SKILL.md) y descarga o copia su contenido.
2. En un asistente compatible con skills, importa el archivo siguiendo las instrucciones de su plataforma. Si no admite skills, puedes adjuntar el archivo o pegar sus instrucciones en una conversación y pedirle que las siga.
3. Indica tu distribución, nivel y objetivo. Por ejemplo:

> Estoy empezando Linux desde cero en Ubuntu. Aplica la skill y enséñame a navegar por directorios. Quiero entender cada parte de los comandos y practicar antes de avanzar.

4. Conserva el resumen de progreso al terminar cada clase para poder retomarla después.

No requiere instalar software del repositorio. Recomendamos una máquina virtual Ubuntu para practicar sin arriesgar archivos personales.

## Ejemplos y estructura

| Archivo | Contenido |
| --- | --- |
| [labs/permisos-linux.html](labs/permisos-linux.html) | Simulador descargable con ocho retos y chuleta |
| [CHANGELOG.md](CHANGELOG.md) | Historial de versiones |
| [SKILL.md](SKILL.md) | Instrucciones y metodología del tutor |
| [examples/primera-clase.md](examples/primera-clase.md) | Ejemplo ilustrativo de clase para principiantes |
| [examples/sin-terminal.md](examples/sin-terminal.md) | Predicción e interpretación con soluciones |
| [docs/validacion.md](docs/validacion.md) | Seis pruebas de comportamiento y plantilla de feedback |
| [LICENSE](LICENSE) | Licencia MIT |

## Estado y límites

El proyecto está en la **v1.3** y la metodología del tutor sigue en la **v1.2**. No es un curso oficial de ASIR ni sustituye la documentación del sistema. El comportamiento depende del asistente y de las herramientas disponibles; el tutor debe verificar los resultados y no inventar ejecuciones ni enlaces.

Puedes colaborar con las [pruebas de calidad](docs/validacion.md). Las pruebas conversacionales siguen pendientes de resultados de usuarios reales; no se presupone que cualquier asistente cumpla las instrucciones. Posibles mejoras: plantillas de seguimiento, itinerario modular y ejemplos adicionales.

## English summary

NAVI Linux Learning v1.3 includes an [offline Linux permissions lab](labs/permisos-linux.html) with eight challenges and a Spanish-language AI tutoring skill for Linux beginners and system administration students. It emphasizes explaining every command, guided hands-on practice, prediction and output interpretation without a terminal, cumulative active recall, error analysis, and assessment based only on previously taught content.

To use it, load [SKILL.md](SKILL.md) into a compatible AI assistant or attach its contents as tutoring instructions. Tell the assistant your Linux distribution, skill level and learning goal. The skill is written in Spanish; you can ask for instruction in another language. The lab works independently of the AI tutor.

## Licencia y contribuciones

MIT. Las sugerencias y mejoras son bienvenidas mediante issues o pull requests. No incluyas datos personales, credenciales ni capturas con información sensible.
