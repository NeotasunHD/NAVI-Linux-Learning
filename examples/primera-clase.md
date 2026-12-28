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
- Resultado esperado: una ruta como `/home/alumno` (tu ruta real puede ser distinta).

El tutor espera el resultado real y pregunta qué representa.

### 2. ¿Qué contiene esta carpeta?

```bash
ls -l
```

- `ls`: lista el contenido del directorio actual.
- `-l`: formato largo, que muestra permisos, propietario, tamaño y otros datos.
- Es una consulta: no modifica archivos.
- El resultado depende del contenido real; una carpeta vacía puede no mostrar entradas.

### 3. Navegar a nuestro directorio personal

```bash
cd ~
```

- `cd`: Change Directory, cambia la carpeta de trabajo de la terminal.
- `~`: Bash expande este símbolo a la ruta del directorio personal.
- Cambia la ubicación de trabajo, no los archivos.
- Si funciona, normalmente no muestra texto. Compruébalo con `pwd` (Print Working Directory, muestra la ruta actual, sin modificar archivos).

## Ejercicios independientes

1. Averigua en qué directorio estás.
2. Muestra el contenido de ese directorio en formato largo.
3. Ve a tu directorio personal y verifica dónde estás.

### Soluciones al final

1. `pwd`: muestra la ruta actual.
2. `ls -l`: lista el contenido con formato largo.
3. `cd ~`: cambia al directorio personal; después `pwd` para comprobar la ubicación.

## Cierre y arrastre

Pregunta: ¿qué comandos de esta clase consultan información y cuál cambia el estado de la terminal? En próximas sesiones se recuperará este conocimiento antes de trabajar con archivos.

Registro de ejemplo (rellenar con evidencia real): conceptos practicados, resultado observado, errores corregidos, dudas pendientes y siguiente tema.
