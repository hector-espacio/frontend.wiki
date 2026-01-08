# Definición seudoclase nth-child()

1. La pseudo-clase :nth-child() es un selector de CSS que permite seleccionar elementos basándose en su posición dentro de un grupo de elementos hermanos.
El argumento even (par) es una palabra clave específica que selecciona todos los elementos cuya posición sea un número par ($2, 4, 6, 8...$).

2. ¿Para qué se utiliza?
Su uso principal en tablas es crear el efecto de "Zebra Striping" (Rayado de Cebra).

    • Legibilidad: Ayuda al ojo humano a seguir una fila de datos de izquierda a derecha sin saltarse de línea.

    • Mantenibilidad: No necesitas poner ```<tr class="gris">``` alternando las filas directamente en la etiqueta tr del html. Si borras una fila, el CSS se recalcula automáticamente y el patrón no se rompe.

3. Ejemplo Práctico: Código Sencillo
A continuación, un ejemplo minimalista donde aplicamos un fondo gris suave solo a las filas pares.
Código HTML y CSS donde aplicamos un fondo gris suave solo a las filas pares.Código HTML y CSS

```
<style>
    tr:nth-child(even) {
      background-color: skyblue; /* Color para filas 2, 4, 6... */
    }
</style>

<table>
    <tr><th>ID</th><th>Producto</th></tr>
    <tr><td>1</td><td>Manzanas</td></tr> <tr><td>2</td><td>Peras</td></tr>    
    <tr><td>3</td><td>Naranjas</td></tr> <tr><td>4</td><td>Plátanos</td></tr> 
</table>
```
<img width="134" height="150" alt="2026-01-08-120403_1366x768_scrot" src="https://github.com/user-attachments/assets/d087b08e-c032-40a1-9c0c-f7e2c2efc536" />




porque se llama nth-child? 
La traducción literal
• En español: n + ésimo = Enésimo (un número de posición cualquiera). Primero, segundo, tercero etc
• En inglés: n + th = nth (un número de posición cualquiera). First, second, third, fourth, fiveth, sixth por eso sigue el th

entonces tr:nth-child significaria los hijos de posicion esima de tr, el conteo empieza desde 1,2,3..n

tr:nth-child(even) hijos pares

# Conclusion: usar la seudoclase nth-child() puede aplicarse a cualquier etiqueta sea p:nth-child(even), img:nth-child(odd) y se aplicara segun el valor dentro del parentesis

tr:nth-child(odd) hijos impares

--- ---
## El css oficial para crear el rayado de cebra estandar es:

```
<!DOCTYPE html>
<html>
<head>
  <style>
    table {
      width: 100%;
      border-collapse: collapse; /*necesario para que no haya distintos celdas separadas por espacios, osea estan pegadas*/
      font-family: sans-serif;
    }

    th, td {
      padding: 10px;
      border: 1px solid #ddd;/*se aplica bordes a cada celda*/
    }

    /* LA MAGIA SUCEDE AQUÍ */
    tr:nth-child(even) {
      background-color: #f2f2f2; /* Color gris claro para filas 2, 4, 6... */
    }

    th {
      background-color: #333;
      color: white;
    }
  </style>
</head>
<body>

  <table>
    <tr><th>ID</th><th>Producto</th></tr>
    <tr><td>1</td><td>Manzanas</td></tr> <tr><td>2</td><td>Peras</td></tr>    <tr><td>3</td><td>Naranjas</td></tr> <tr><td>4</td><td>Plátanos</td></tr> </table>

</body>
</html>
```
<img width="544" height="247" alt="2026-01-08-123634_1366x768_scrot" src="https://github.com/user-attachments/assets/58c80944-abce-40a8-a847-071719fe68f1" />
