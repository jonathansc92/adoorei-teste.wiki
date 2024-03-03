# Produtos

* **Listar produtos disponíveis**: **[GET]** `/api/products`

* Mostrar um produto: **[GET]** `/api/products/1`

* Salvar um produto: **[POST]** `/api/products`, payload: `{ "name": "{name}", "description": "{description}", "price": {price} }`

* Alterar um produto: **[PUT]** `/api/products/1`, payload: `{ "name": "{name}", "description": "{description}", "price": {price} }`

* Excluir um produto: **[DELETE]** `/api/products/1`

# Pedidos (Vendas)

* **Consultar vendas realizadas**: **[GET]** `/api/orders`, para consultar uma venda por status basta adicionar a query string `/api/orders?status=cancelled`

* **Consultar uma venda específica**: **[GET]** `/api/orders/1`

* **Cadastrar nova venda**: **[POST]** `{
    "products": [
        {
            "product_id": 1,
            "amount": 1
        },
        {
            "product_id": 2,
            "amount": 2
        }
    ]
}`

* **Cancelar uma venda:** **[POST]** `/api/orders/cancel/{idPedido}`

* **Cadastrar novas produtos a uma venda**: **[POST]** `{
    "product_id": 1,
    "order_id": 1,
    "amount": 2
}`