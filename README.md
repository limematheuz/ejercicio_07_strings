# ejercicio_07_strings
Ejercicio 07: Question - Test de Java

Programa interactivo por consola desarrollado en Java que presenta un cuestionario de 50 preguntas sobre los fundamentos del lenguaje.

## Estructura del Proyecto

El código está dividido en tres archivos para separar los datos de la lógica del programa:

* `preguntas.java`: Contiene el array con los 50 enunciados de las preguntas.
* `respuestas.java`: Contiene los arrays paralelos con las opciones (`a, b, c, d`) y las respuestas correctas.
* `Main.java`: Ejecuta el flujo principal, lee la entrada del usuario por teclado y valida las respuestas.

## Funcionamiento

1. El programa muestra cada pregunta junto con sus cuatro opciones.
2. El usuario debe responder introduciendo `a`, `b`, `c` o `d` (no distingue entre mayúsculas y minúsculas).
3. Si la opción es válida, indica si es **Respuesta correcta** o **Respuesta incorrecta** y avanza a la siguiente.
4. Si se introduce cualquier otro carácter, muestra **Respuesta no válida** y el programa finaliza inmediatamente.

## Cómo ejecutarlo

Desde la terminal, dentro de la carpeta donde se encuentran los archivos `.java`:

```bash
# Compilar los archivos
javac Main.java preguntas.java respuestas.java

# Ejecutar el programa
java Main