## Store
### DB Diagram

![DB diagram](https://github.com/noel-ellis/ecommerce_website/blob/main/wiki_images/store_diagram.jpg)

## Cart Class
  ### Methods
  - **add**(*product: ProductVariant, product_qty: int*) returns None
  - **update_qty**(*product: ProductVariant, product_qty: int*) returns None
  - **delete**(*product: ProductVariant*) returns None or 404 (int)
  - **count_total_price**() returns Int
  - **count_product_qty**(product_variant: ProductVariant) returns Int, total qty of product_variant in a Cart
  - **clear**() returns None
  - **\_\_len\_\_**(): returns an Int amount of product variants in cart
  - **\_\_iter\_\_**(): yields a Dict for every product variant saved in a cart. The dictionary contains detailed info about the product variant:
    - product_qty 
    - product_price
    - product_subtotal
    - product_name
    - product_description
    - product_image
    - product_slug
    - product_id
    - product_variant_id
    - product_color
    - product_color_id
    - product_size
    - product_availability

## Wishlist Class
  ### Methods
  - **add**(*product: ProductVariant*) returns None
  - **delete**(*product: ProductVariant*) returns None or 404 (int)
  - **contains**(*product: ProductVariant*) returns Boolean
  - **\_\_str\_\_**(): returns a List containing ids of every product variant saved in a wishlist
  - **\_\_len\_\_**(): returns an Int amount of product variants saved in a wishlist
  - **\_\_iter\_\_**(): yields a Dict for every product variant saved in a wishlist. The dictionary contains detailed info about the product variant:
    - id: ProductVariant.id
    - product__id: ProductVariant.Product.id
    - color__id: ProductVariant.color.id
    - size: ProductVariant.size
    - name: Product.ProductVariant.name
    - slug: Product.ProductVariant.slug
    - material: Product.ProductVariant.material
    - color: ProductVariant.color
    - price: Product.ProductVariant.price
    - image: ProductVariant.image
