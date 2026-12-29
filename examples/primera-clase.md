# Ejemplo de clase: localizarse y navegar por Linux

> Ejemplo ilustrativo, no transcripción de una sesión real. Nivel inicial, Ubuntu y terminal Bash. No requiere permisos de administrador.

## Objetivo

Comprender el directorio actual, listar su contenido y navegar por el sistema.

## Inicio: recuperación activa

Si ya has practicado antes: ¿qué diferencia hay entre una ruta absoluta y una relativa? Si es tu primera clase, el tutor explica el concepto sin evaluarte.

## Práctica guiada

### 1. ¿Dónde estoy?

```bash
pwd
```

- `pwd`: Print Working Directory. Muestra la ruta absoluta de la carpeta actual.
- No recibe argumentos en este ejemplo ni modifica archivos.
- En general, el resultado es una ruta absoluta; la ubicación real depende de la terminal.

**Predicción sin terminal:** imagina que tu carpeta actual es `/home/alumno/practicas`. ¿Qué ruta mostraría `pwd`? ¿Cambiaría de carpeta? El tutor espera la respuesta, pide una justificación y la comenta antes de pedir la ejecución. Después espera el resultado real y pregunta qué representa.

### 2. ¿Qué contiene esta carpeta?

```bash
ls -l
```

- `ls`: lista el contenido del directorio actual.
- `-l`: formato largo, que muestra permisos, propietario, tamaño y otros datos.
- Es una consulta: no modifica archivos.
- El resultado depende del contenido real; una carpeta vacía puede mostrar solo el total.

**Predicción sin terminal:** en una carpeta sin archivos ni subdirectorios visibles, ¿esperas ver filas con nombres de archivos? ¿Cambiaría algo en el sistema? El tutor espera la respuesta antes de pasar a la comprobación.

### 3. Navegar a nuestro directorio personal

```bash
cd ~
```

- `cd`: Change Directory, cambia la carpeta de trabajo de la terminal.
- `~`: Bash expande este símbolo a la ruta del directorio personal.
- Cambia la ubicación de trabajo, no los archivos.
- Si funciona, normalmente no muestra texto.

**Predicción sin terminal:** si estás en `/home/alumno/practicas` y tu directorio personal es `/home/alumno`, ¿dónde estarás después de `cd ~`? ¿Se habrá movido algún archivo? El tutor espera la explicación antes de comprobarlo con `pwd` (Print Working Directory, muestra la ruta absoluta actual, sin modificar archivos).

## Ejercicios independientes

1. Muestra la ruta absoluta del directorio actual.
2. Lista las entradas visibles de ese directorio en formato largo.
3. Entra en tu directorio personal y verifica la ruta actual.

### Soluciones al final

1. `pwd` (Print Working Directory): muestra la ruta absoluta actual; no recibe argumentos en este ejemplo ni modifica archivos.
2. `ls -l`: `ls` lista las entradas visibles del directorio actual; `-l` activa el formato largo con permisos, propietario, tamaño y otros datos. No modifica archivos.
3. `cd ~`: `cd` (Change Directory) cambia la ubicación de trabajo; `~` se expande a la ruta del directorio personal. No mueve archivos. Después, `pwd` (Print Working Directory) muestra la ubicación resultante sin modificarla.

## Cierre y arrastre

Pregunta: ¿qué comandos de esta clase consultan información y cuál cambia el estado de la terminal? En próximas sesiones se recuperará este conocimiento antes de trabajar con archivos.

Registro de ejemplo (rellenar con evidencia real): conceptos practicados, resultado observado, errores corregidos, dudas pendientes y siguiente tema.
