# outer-joins-ministore
Tu README debe responder las siguientes preguntas con argumentos propios y ejemplos concretos del ejercicio:

¿Por qué usaste LEFT JOIN para la Consulta 1 y no INNER JOIN? ¿Qué se perdería si usaras INNER JOIN?
Use LEFT JOIN para que el resultado muestre los valores NULL, usando INNER JOIN los ignoraria.

¿Por qué usaste RIGHT JOIN para la Consulta 2? ¿Qué tabla está a la izquierda y cuál a la derecha en tu consulta?
Ya que la iabla productos es la primera (izquierda) y la tabla ventas es la segunda (derecha) utilice RIGHT JOIN para priorizar los resultados de venta y visualizar los NULL de la tabla productos.

¿Qué representan los valores NULL en cada resultado? Explicá con un ejemplo concreto de los datos qué significa que venta_id sea NULL en la Consulta 1 y que producto_id de productos sea NULL en la Consulta 2.
Los resultados NULL de la consulta 1 representa que productos no tienen asociados un id de venta, es decir, no fueron vendidos.
Los resultados NULL de la consutla 2 representa que ventas no tienen asociado un id de producto, puede ser por un error de carga o perdida de datos. Se realizo una venta, pero no sabemos de que producto.

¿Cuándo usarías FULL OUTER JOIN en un caso real de negocio?
Usaria para tener una vision general de las tablas y todos sus resultados nulos, pudiendo identificar errores de carga, faltantes o productos sin ventas registradas.
