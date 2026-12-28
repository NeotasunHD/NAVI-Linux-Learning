# Práctica sin terminal: interpretar y predecir

Ejercicio ilustrativo. No ejecutar comandos durante las preguntas. Los datos son ficticios.

## 1. Interpretar una salida

El comando `ls -l` lista los archivos y directorios en formato largo: `ls` significa listar, y `-l` activa el formato largo. Una salida simulada es:

```text
-rw-r----- 1 alumno equipo 120 dic 28 10:00 informe.txt
```

- ¿Qué permisos tiene el propietario?
- ¿Puede escribir el grupo?
- ¿Qué permisos tienen los demás?
- ¿Es un archivo regular o un directorio?

## 2. Predecir un resultado

Supón que estás en un laboratorio donde `incidencias.txt` contiene estas tres líneas:

```text
INFO Inicio correcto
ERROR Disco lleno
INFO Servicio activo
```

`grep` busca líneas que coinciden con un patrón en el archivo indicado. En `grep ERROR incidencias.txt`, el patrón es `ERROR` y el argumento final es el archivo.

- ¿Qué línea esperas que muestre?
- ¿Modificará el archivo?
- ¿Cómo cambiaría tu respuesta si no hubiera ninguna coincidencia?

## 3. Comprobar y razonar

Explica tus respuestas antes de abrir la terminal. Después, si dispones de un laboratorio con datos equivalentes, verifica el resultado de forma segura.

## Soluciones

1. El primer carácter `-` identifica un archivo regular. El propietario tiene lectura y escritura (`rw-`), el grupo solo lectura (`r--`), y los demás no tienen permisos (`---`), según los bits de modo mostrados. Otros mecanismos de control de acceso pueden influir.
2. Aparecerá `ERROR Disco lleno`. La búsqueda solo consulta; no modifica el archivo. Sin coincidencias, normalmente no muestra ninguna línea y devuelve un código de salida 1, siempre que no haya otro error.

El tutor debe corregir la justificación, no solo el resultado.
