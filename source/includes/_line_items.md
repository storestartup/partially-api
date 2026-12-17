# Line Items

## Create a line item

```shell
curl "https://partial.ly/api/line_item" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -X POST \
  --data '{"payment_plan_id": "4a2da2b5-ccbc-4631-93ad-ea30da49a412", "amount": 5.99, "description": "adjustment"}'
```

```javascript
// examples use the request library
// https://github.com/request/request
var request = require('request');

var options = {
  url: 'https://partial.ly/api/line_item',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: "application/json",
    'Content-Type': 'application/json'
  },
  method: 'POST',
  json: true,
  body: {
    payment_plan_id: '4a2da2b5-ccbc-4631-93ad-ea30da49a412',
    amount: 5.99,
    description: 'adjustment'
  }
};

request(options, function (error, response, payment) {
  // asynchronous callback function
});
```

> The above command returns JSON structured like this:

```json
{
    "amount": 5.99,
    "description": "adjustment",
    "dynamic": false,
    "dynamic_type": "generic",
    "id": "2faa91f1-7b01-4111-9af9-967e70c272e8",
    "inserted_at": "2019-02-22T15:24:23",
    "meta": null,
    "quantity": 1
}
```

> To add a shipping line item instead of a product, send `dynamic` and `dynamic_type`:

```shell
curl "https://partial.ly/api/line_item" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -X POST \
  --data '{"payment_plan_id": "4a2da2b5-ccbc-4631-93ad-ea30da49a412", "amount": 12.50, "description": "Ground shipping", "dynamic": true, "dynamic_type": "shipping"}'
```

```javascript
var options = {
  url: 'https://partial.ly/api/line_item',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: "application/json",
    'Content-Type': 'application/json'
  },
  method: 'POST',
  json: true,
  body: {
    payment_plan_id: '4a2da2b5-ccbc-4631-93ad-ea30da49a412',
    amount: 12.50,
    description: 'Ground shipping',
    dynamic: true,
    dynamic_type: 'shipping'
  }
};

request(options, function (error, response, item) {
  // asynchronous callback function
});
```

Adds a new line item to a payment plan. This can only be done on payment plans not in the open or paid statuses.

Adding a new line item to a payment plan will automatically adjust the payment plan total.

Line item amounts can be negative to decrease a payment plan amount, for example to give a customer a discount.

A line item is either a product or, with `dynamic` set to true, a shipping, tax, discount, or fee line. Dynamic line items are shown separately from the products on the payment plan. Adding a product line item increases both the payment plan's `amount` and its `subtotal`, while adding a dynamic line item only increases the `amount`.

Setting a `dynamic_type` other than `generic` makes a line item dynamic, so `dynamic` can be left out. Discount line items are always stored as a negative amount, whether the amount is sent as positive or negative.

### HTTP Request

`POST /line_item`

### Parameters
Parameter | Type | Required | Description
--------- | -----------  | -------- | ------
payment_plan_id | string | yes | id of the payment plan to add the line item to
amount | decimal | yes | The unit price of the line item. May be positive or negative
description | string | yes | the line item's description
quantity | integer | no | The quantity of the line item. Defaults to 1 if not specified
dynamic | boolean | no | set to true for a shipping, tax, discount, or fee line item. Defaults to false
dynamic_type | string | no | generic, shipping, tax, discount, or fee. Defaults to generic, which is a product, or a fee when `dynamic` is true
image | string | no | URL to an image for the line item
weight | decimal | no | weight of the line item
weight_units | string | no | g, kg, oz, or lb. defaults to lb
meta | object | no | additional meta information about the line item
integration | string | no | third party service to send line item to, ex. "shopify" or "bigcommerce"
integration_id | string | no | line item id for third party service 

## Delete a line item

```shell
curl "https://partial.ly/api/line_item/a9bec449-da6e-4dea-ad4a-a716aa90d40c" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -X DELETE
```

```javascript
// examples use the request library
// https://github.com/request/request
var request = require('request');

var options = {
  url: 'https://partial.ly/api/line_item/a9bec449-da6e-4dea-ad4a-a716aa90d40c',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: 'application/json'
  },
  method: 'DELETE'
};

request(options, function (error, response, body) {
  // asynchronous callback function
});
```

> The above command returns JSON structured like this:

```json
{
    "message": "LineItem deleted"
}
```
Deletes a line item. This can only be done on payment plans not in the open or paid statuses.

Deleting a line item will automatically decrease the associated payment plan's total amount. Deleting a product line item also decreases the payment plan's `subtotal`.

`DELETE /line_item/:id`

*replace :id with the id of the line item to delete*
