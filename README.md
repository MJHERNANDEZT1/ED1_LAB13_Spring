# ED1 LAB13 - APIs con Spring Boot

Este proyecto resuelve el Laboratorio No. 13 de Estructura de Datos I: API de productos y API de carrito de compras.

## Endpoints implementados

### Productos

#### POST `/product`
Crea un producto nuevo. El producto inicia con `quantity = 0`.

Ejemplo:
```json
{
  "name": "Elotes",
  "price": 0.1
}
```

Validaciones:
- `price` debe ser mayor a 0.
- `name` no debe venir vacío.
- Si la validación falla, retorna `400 Bad Request`.
- Si se crea correctamente, retorna `200 OK`.

#### GET `/product`
Devuelve todos los productos registrados.

#### GET `/product/{id}`
Devuelve un producto por ID.

Validación:
- Si el producto no existe, retorna `404 Not Found`.

#### PUT `/product/{id}`
Actualiza el precio y la cantidad de un producto existente.

Ejemplo:
```json
{
  "price": 10.50,
  "quantity": 3
}
```

Validaciones:
- `price` debe ser mayor a 0.
- `quantity` debe ser mayor o igual a 0.
- Si la validación falla, retorna `400 Bad Request`.
- Si el producto no existe, retorna `404 Not Found`.
- Si se actualiza correctamente, retorna `200 OK`.

### Carritos

#### POST `/cart`
Crea un carrito de compras.

Ejemplo:
```json
{
  "cartItems": [
    {
      "productId": 1,
      "quantity": 5
    },
    {
      "productId": 2,
      "quantity": 10
    }
  ]
}
```

Validaciones:
- Todos los productos deben existir.
- La cantidad a comprar debe ser mayor a 0.
- Debe existir suficiente inventario.
- Al crear el carrito, la cantidad comprada se resta del inventario.
- Si algo falla, retorna `400 Bad Request`.
- Si se crea correctamente, retorna `201 Created`.

#### GET `/cart/{id}`
Devuelve un carrito por ID.

Validación:
- Si el carrito no existe, retorna `404 Not Found`.

## Estructura del proyecto

```text
src/main/java/com/ed1/lab13
├── controller
│   ├── CartController.java
│   └── ProductController.java
├── entity
│   ├── Cart.java
│   ├── CartItem.java
│   └── Product.java
├── model
│   ├── CartItemRequest.java
│   ├── CartRequest.java
│   ├── ProductRequest.java
│   └── ProductUpdateRequest.java
├── repository
│   ├── CartRepository.java
│   └── ProductRepository.java
├── service
│   ├── CartService.java
│   └── ProductService.java
└── Lab13Application.java
```

## Cómo ejecutarlo

1. Abrir el proyecto en IntelliJ IDEA.
2. Esperar a que Maven descargue las dependencias.
3. Ejecutar la clase `Lab13Application`.
4. Probar los endpoints con Postman o Insomnia.

También se puede ejecutar con:

```bash
mvn spring-boot:run
```

## Base de datos

Se usa H2 en memoria, por lo que los datos se reinician cada vez que se ejecuta la aplicación.
