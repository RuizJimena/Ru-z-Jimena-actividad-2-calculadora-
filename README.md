# Calculadora Segura con Manejo de Excepciones

Aplicación interactiva en Python orientada a objetos para realizar operaciones aritméticas y validar entradas sin que el programa se detenga ante errores comunes, incluyendo manejo específico de `ZeroDivisionError` y `ValueError`, estructura `try/except/else/finally`, propagación de excepciones y registro de historial.

## Estructura del proyecto

* `calculadora_segura.py`: Contiene las clases `RegistroOperacion` y `CalculadoraSegura`, las operaciones aritméticas (`sumar`, `restar`, `multiplicar`, `dividir`, `promedio`, `raiz_cuadrada`, `convertir_texto_a_numero`), la lectura segura de números (`obtener_numero`), el despachador con `try/except/else/finally` (`calcular`), el historial y la demostración de propagación (`propagar_error`).
* `main.py`: Implementa el menú interactivo en consola y coordina la ejecución de las opciones del 1 al 9.
* `.vscode/settings.json`: Configuración básica del entorno para Visual Studio Code.

## Requisitos y ejecución

* **Python 3.10+** instalado en el equipo.

Para ejecutar la calculadora desde la terminal o desde la terminal integrada de Visual Studio Code:

```bash
python3 main.py
