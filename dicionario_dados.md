# Dicionário de dados

Tabelas do [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), com os nomes usados no banco de dados deste projeto.

A coluna **Liga com** mostra as chaves que conectam uma tabela a outra nos JOINs.

## orders (pedidos)

| Coluna | O que significa | Liga com |
|---|---|---|
| order_id | Código único do pedido | order_items, payments, reviews |
| customer_id | Código do cliente naquele pedido | customers |
| order_status | Situação do pedido (delivered, shipped, canceled, unavailable...) | |
| order_purchase_timestamp | Data e hora da compra | |
| order_approved_at | Data e hora da aprovação do pagamento | |
| order_delivered_carrier_date | Data em que o pedido foi entregue à transportadora | |
| order_delivered_customer_date | Data em que o cliente recebeu o pedido | |
| order_estimated_delivery_date | Data de entrega prevista, informada ao cliente na compra | |

## order_items (itens dos pedidos)

| Coluna | O que significa | Liga com |
|---|---|---|
| order_id | Pedido ao qual o item pertence | orders |
| order_item_id | Número do item dentro do pedido (1, 2, 3...) | |
| product_id | Produto vendido | products |
| seller_id | Vendedor do item | sellers |
| shipping_limit_date | Prazo para o vendedor despachar o item | |
| price | Preço do item (R$) | |
| freight_value | Valor do frete do item (R$) | |

## customers (clientes)

| Coluna | O que significa | Liga com |
|---|---|---|
| customer_id | Código do cliente em cada pedido (muda a cada compra) | orders |
| customer_unique_id | Código único da pessoa. Use para contar clientes e medir recompra | |
| customer_zip_code_prefix | 5 primeiros dígitos do CEP do cliente | geolocation |
| customer_city | Cidade do cliente | |
| customer_state | Estado do cliente (UF) | |

## products (produtos)

| Coluna | O que significa | Liga com |
|---|---|---|
| product_id | Código único do produto | order_items |
| product_category_name | Categoria do produto, em português | category_translation |
| product_name_lenght | Quantidade de letras do nome do produto (o erro "lenght" vem do dataset original) | |
| product_description_lenght | Quantidade de letras da descrição do produto | |
| product_photos_qty | Quantidade de fotos do anúncio | |
| product_weight_g | Peso do produto, em gramas | |
| product_length_cm | Comprimento do produto, em cm | |
| product_height_cm | Altura do produto, em cm | |
| product_width_cm | Largura do produto, em cm | |

## payments (pagamentos)

| Coluna | O que significa | Liga com |
|---|---|---|
| order_id | Pedido ao qual o pagamento pertence | orders |
| payment_sequential | Ordem do pagamento, quando o pedido usa mais de uma forma de pagar | |
| payment_type | Forma de pagamento (credit_card, boleto, voucher, debit_card) | |
| payment_installments | Número de parcelas | |
| payment_value | Valor pago (R$) | |

## reviews (avaliações)

| Coluna | O que significa | Liga com |
|---|---|---|
| review_id | Código da avaliação | |
| order_id | Pedido avaliado | orders |
| review_score | Nota do cliente, de 1 a 5 | |
| review_comment_title | Título do comentário (muitas vezes vazio) | |
| review_comment_message | Texto do comentário (muitas vezes vazio) | |
| review_creation_date | Data em que a pesquisa de satisfação foi enviada | |
| review_answer_timestamp | Data e hora em que o cliente respondeu | |

## sellers (vendedores)

| Coluna | O que significa | Liga com |
|---|---|---|
| seller_id | Código único do vendedor | order_items |
| seller_zip_code_prefix | 5 primeiros dígitos do CEP do vendedor | geolocation |
| seller_city | Cidade do vendedor | |
| seller_state | Estado do vendedor (UF) | |

## geolocation (geolocalização)

| Coluna | O que significa | Liga com |
|---|---|---|
| geolocation_zip_code_prefix | 5 primeiros dígitos do CEP (o mesmo CEP aparece em várias linhas) | customers, sellers |
| geolocation_lat | Latitude | |
| geolocation_lng | Longitude | |
| geolocation_city | Cidade | |
| geolocation_state | Estado (UF) | |

## category_translation (tradução das categorias)

| Coluna | O que significa | Liga com |
|---|---|---|
| product_category_name | Nome da categoria em português | products |
| product_category_name_english | Nome da categoria em inglês | |
