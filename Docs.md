## DB Schema
![DB diagram](https://github.com/noel-ellis/ecommerce_website/blob/main/wiki_images/Ecomm_dbdata.png)

## Store
The idea behind the schema is that each product represent a unique shoe model. But each model can have different size/color variations. Thus, we have a Product class that reflects the basic model, and a ProductVariation class that specifies its color and size. This differentiation allows the system to precisely track product availability for each possible color-size permutation.

### ProductListView
Displays list of all existing product variants

context = 
- "page_obj": Django page object, ultimately containing a list of ProductVariant objects
- "sizes": list of all possible sizes
- "colors": list of Color objects
- "materials": list of Material objects
- "categories": list of Category objects
- "search_query": user's search query

### ProductDetailView
While Product*List*View simply displays all existing product variants, Product*Detail*View determines to which product the chosen variant is linked to, and then pulls all other variants linked to it together in a single page. It allows the user to quickly find and buy the product they need. 
Additionally, the view displays which particular variants were added to the wishlist, allowing users to track desired items more easily, and streamlining the shopping experience. 

More specifically, **get**(*request, slug*) method calls the following functions:
1.  **get_product**(*slug*) returns a Product object, associated with the specified *slug*
2. **get_wishlist**(*request*) returns a Wishlist object, associated with user's session, passed in *request*
3. **get_product_variants_data**(*product, wishlist*) returns a dictionary with the detailed data about all the product permutations in the following format:
* product_variants_data = {size: {'color_id': color_id, 'color_code': color_code, 'color_name': color_name, 'in_wishlist': in_wishlist}}

Then, product_variants_data is added to *context*, along with parent Product object, a list of related images, and a list of ProductVariant objects, that are currently promoted. *Context* is then served to the front-end.

The resulting *context* is structured in the following way:
context =
- "product": Product object,
- "images": list of related image urls,
- "product_variants_data": product_variants_data,
- "promo": list of ProductVariant objects

## Cart
  ### Properties
  - **total_price**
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

## Wishlist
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

## Users
### Settings View
Returns:
- 'user_form': UserUpdateForm(instance=request.user)
- 'address_form': DeliveryInfoForm()
- 'address_info': list[DeliveryInfo(user=request.user.id)]
- 'order_history': dict, containing all the info related to user's orders
#### Structure of order_history
order_history[Order.id] =
- 'created_at': Order.created_at
- 'updated_at': Order.updated_at
- 'paid': Order.paid
- 'status': Order.status
- 'delivery_info': {'country': DeliveryInfo.country, 'state': DeliveryInfo.state, 'zip': DeliveryInfo.zip, 'address': DeliveryInfo.address}
- 'ordered_items': ordered_items_data[ProductVariant.id] =
    - 'price': OrderedItem.price
    - 'quantity': OrderedItem.quantity
    - 'product_name': Product.name
    - 'product_slug': Product.slug
- 'total_price': float

## Payment, Orders
### Checkout View
Returns:
- 'client_secret': stripe.PaymentIntent.client_secret; created with request.user.id and Cart.count_total_price()
- 'address_info': list[DeliveryInfo(user=request.user.id)]
- 'user_info': UserBase(id=request.user.id)
### index.js, atteched to checkout.html
- mounts Stripe card element on an element with id="card-element"
- displays Stripe card errors in an element with id="card-errors"
- listens to clicks on the button with id="checkout-submit"
    - pulls data-id, data-country, data-state, data-address from a chosen input[name="address-radio"] element 
    - pulls values of '#first-name', '#last-name', '#email', '#phone-number' elements
    - pulls data-secret from '#checkout-submit' element, which is stripe.PaymentIntent.client_secret passed earlier from the checkout view
    - sends a POST request to '/orders/new/', passing data-secret, data-id, and CSRF_TOKEN. Creates an order in the db
    - if successful, sends a request to Stripe API to confirm the payment, passing card element, and the rest of the obtained data
    - if successful, redirects the user to '/orders/orderplaced/' endpoint, which clears their cart
### stripe_webhook View
- if gets a request with an event type 'payment_intent.succeeded', uses payment_confirmation(order_key) to update the related Order object with paid=True. 

