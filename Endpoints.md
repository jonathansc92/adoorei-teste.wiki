# Produtos

Lista de produtos: **[GET]** `/api/products`

Mostrar um produto: **[GET]** `/api/products/1`

Salvar um produto: **[POST]** `/api/products`, payload: `{ "name": "{name}", "description": "{description}", "price": {price} }`

Alterar um produto: **[PUT]** `/api/products/1`, payload: `{ "name": "{name}", "description": "{description}", "price": {price} }`

Excluir um produto: **[DELETE]** `/api/products/1`

# Pedidos (Vendas)

Lista de pedidos: **[GET]** `/api/orders`

Mostrar um pedido: **[GET]** `/api/orders/1`

Salvar um pedido: **[POST]** `{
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

Cancelar um pedido: **[POST]** `/api/orders/cancel/{idPedido}`

Adicionar um produto no pedido: **[POST]** `{
    "product_id": 1,
    "order_id": 1,
    "amount": 2
}`