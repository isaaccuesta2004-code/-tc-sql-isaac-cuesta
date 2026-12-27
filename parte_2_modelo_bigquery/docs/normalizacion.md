# Normalización de la base de datos de IberTech

El modelo de datos de IberTech se ha diseñado siguiendo las tres primeras formas normales, con el objetivo de reducir la redundancia de información y evitar inconsistencias en los datos.

## 1. Primera Forma Normal (1NF)

Todas las tablas disponen de una clave primaria que permite identificar cada registro de forma única.

Los campos contienen valores atómicos, evitando almacenar
listas de valores dentro de una misma columna.

Por ejemplo, cuando un cliente realiza un pedido con varios productos, cada producto se registra en una fila independiente de la tabla order_items, manteniendo el mismo identificador de pedido.

## 2. Segunda Forma Normal (2NF)

El modelo cumple la primera forma normal y no presenta
dependencias parciales respecto a sus claves candidatas.

Todas las tablas disponen de claves primarias simples.

En la tabla order_items, los atributos quantity, unit_price, unit_cost y discount representan información específica de cada línea de pedido.

Por otro lado, los datos propios del producto, como su nombre y marca, se almacenan en la tabla products evitando repetir esta información en cada línea de pedido.

## 3. Tercera Forma Normal (3NF)

El modelo cumple la segunda forma normal y evita las
dependencias transitivas entre atributos no clave.

En la tabla orders únicamente se almacena el identificador
del cliente (customer_id), mientras que sus datos personales se encuentran en la tabla customers.

Del mismo modo, en la tabla products se almacena el
identificador de la categoría (category_id), evitando repetir su nombre y descripción en cada producto.

Por último, las valoraciones se relacionan directamente con las líneas de pedido mediante order_item_id, evitando almacenar nuevamente los identificadores del cliente y del producto.

De esta forma, se reduce la redundancia de información y se evitan inconsistencias durante la actualización de los datos.

## 4. Justificación de las decisiones de diseño

### 4.1. Relación entre pedidos y productos

La relación entre pedidos y productos es de muchos a muchos (N:M),
ya que un pedido puede contener varios productos y un producto
puede aparecer en diferentes pedidos.

Por este motivo, se ha creado la tabla intermedia order_items,
que permite almacenar la cantidad, el precio unitario, el coste
y el descuento correspondiente a cada línea de pedido.

### 4.2. Almacenamiento del precio unitario

Se ha incluido el campo unit_price en order_items porque el precio de un producto puede variar con el tiempo.

De esta manera, se conserva el precio al que se realizó cada venta, permitiendo calcular correctamente los ingresos históricos.

El mismo criterio se aplica al campo unit_cost para calcular los márgenes comerciales.

### 4.3. Almacenamiento del país del cliente

Se ha decidido almacenar el campo country directamente en
customers debido a que únicamente necesitamos conocer el país de residencia del cliente.

Crear una tabla independiente para los países supondría añadir complejidad al modelo sin aportar información adicional.

### 4.4. Datos del cliente en los pedidos

Almacenar el nombre del cliente en orders supondría incumplir la tercera forma normal, ya que existiría una dependencia transitiva entre el identificador del pedido, el identificador del cliente y su nombre.

Por ello, se utiliza customer_id como clave foránea.