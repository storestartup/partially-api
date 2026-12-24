# Payment Schedules

A payment schedule represents the terms and schedule for a payment plan. A payment plan can have multiple payment schedules if the customer makes a one off payment that adjusts the current payment schedule. A payment plan only has one active payment schedule  

## Update a payment schedule

```shell
curl "https://partial.ly/api/payment_schedule/64823d54-9d47-4cd9-9db0-b293294ca341" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -X PUT \
  --data '{"term": 3}'
```

```javascript
// examples use the request library
// https://github.com/request/request
var request = require('request');

var options = {
  url: 'https://partial.ly/api/payment_schedule/64823d54-9d47-4cd9-9db0-b293294ca341',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: 'application/json',
    'Content-Type': 'application/json'
  },
  method: 'PUT',
  json: true,
  body: {
    term: 3
  }
};

request(options, function (error, response, body) {
  // asynchronous callback function
});
```

> The above command returns JSON structured like this:

```json
{
    "payment_schedule": {
        "term_units": "months",
        "term": 3,
        "starts_date": null,
        "starts_auto": true,
        "repay_by_date": "2019-03-21",
        "payment_amount": 256.25,
        "num_payments": 3,
        "inserted_at": "2018-12-21T22:01:18.623163",
        "id": "64823d54-9d47-4cd9-9db0-b293294ca341",
        "frequency_units": "months",
        "frequency": 1,
        "down_payment_amount": 256.25,
        "description": null,
        "contract_signed_date": null,
        "contract_signature": null,
        "contract_body": "By submitting your order and authorizing the charges on your card...",
        "balance": 768.75,
        "auto_process": true,
        "amount": 1025
    },
    "installments": [
        {
            "scheduled": "2019-01-21T22:10:14.518787Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 256.25
        },
        {
            "scheduled": "2019-02-21T22:10:14.518787Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 256.25
        },
        {
            "scheduled": "2019-03-21T22:10:14.518787Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 256.25
        }
    ]
}
```

Can only be done for active schedules of plans in *checkout* status. If customer flexibility enabled, updates either the term, frequency, or down payment, and reevaluates the payment schedule and installments.

### HTTP request
`PUT /payment_schedule/:id`

### Parameters

Parameter | Description
--------- | -----------
down_payment_amount | amount of down payment
term | term or length of payment plan
frequency | frequency of payments
term_units | type of units for the term
term_date | final payment date when using term_units=date
frequency_units | type of units for the payment frequency
frequency_days | array of specific days of the month for payments, when using frequency_units=days_month
starts_auto | whether or not to automatically schedule the first installment relative to today's date
starts_date | date of the first scheduled installment, or the date a calendar rule starts from
rrule, workday_roll, workday_region, exdates | see [calendar rule schedules](#calendar-rule-schedules)
installments | see [custom installments](#custom-installments). Replaces all of the payment schedule's installments

To change a payment schedule with a calendar rule or custom installments back to a regular one, send *frequency_units*, *frequency*, *term_units*, *term*, and *starts_auto*.

## Get contract pdf

Gets the binary pdf of the signed contract

### HTTP Request

`GET /payment_schedule/contract_pdf/:id`

## Create a new payment schedule

```shell
curl "https://partial.ly/api/payment_schedule" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -X POST \
  --data '{"payment_plan_id": "71f98dc3-6d89-4e56-b14b-c0e27dac0158", "amount": 188.88, "term": 1, "term_units": "months", "frequency": 1, "frequency_units": "weeks"}'
```

```javascript
// examples use the request library
// https://github.com/request/request
var request = require('request');

var options = {
  url: 'https://partial.ly/api/payment_schedule',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: 'application/json',
    'Content-Type': 'application/json'
  },
  method: 'POST',
  json: true,
  body: {
    payment_plan_id: '71f98dc3-6d89-4e56-b14b-c0e27dac0158',
    amount: 188.88,
    term: 1,
    term_units: 'months',
    frequency: 1,
    frequency_units: 'weeks'
  }
};

request(options, function (error, response, body) {
  // asynchronous callback function
});
```

> The above command returns JSON structured like this:

```json
{
    "payment_schedule": {
        "term_units": "months",
        "term": 1,
        "starts_date": null,
        "starts_auto": true,
        "repay_by_date": "2018-12-26",
        "payment_amount": 47.21,
        "num_payments": 4,
        "inserted_at": "2018-11-28T20:49:46.792362",
        "id": "0ec6f76b-8675-449f-9414-ccf44cc9c148",
        "frequency_units": "weeks",
        "frequency": 1,
        "down_payment_amount": 0,
        "description": null,
        "contract_signed_date": null,
        "contract_signature": null,
        "contract_body": null,
        "balance": 188.8,
        "auto_process": true,
        "amount": 188.8
    },
    "installments": [
        {
            "scheduled": "2018-12-05T20:49:46.791705Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 47.21
        },
        {
            "scheduled": "2018-12-12T20:49:46.791705Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 47.21
        },
        {
            "scheduled": "2018-12-19T20:49:46.791705Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 47.21
        },
        {
            "scheduled": "2018-12-26T20:49:46.791705Z",
            "retry_number": 0,
            "inserted_at": null,
            "id": null,
            "amount": 47.17
        }
    ]
}
```

Creates a new PaymentSchedule for a PaymentPlan,
making it the active schedule and deactivating all others.
Can't be done for open or paid status plans.

### HTTP Request

`POST /payment_schedule`

### Parameters

Parameter | Type | Required | Default | Description
--------- | -----------  | ----------- | -------- | ------
payment_plan_id | string | yes | | id of the payment plan
amount |  decimal | yes | | amount of the payment schedule
auto_process | boolean | no | true | true to automatically schedule future payments, false for manual payments
description | string | no | | for manual payment schedules (auto_process=false), a description of how the payments will be processed
currency | string | no | currency in merchant settings | The currency to use for payment plans
down_payment | decimal | no | 0 | the amount or percent of down payment required, depending on down_payment_type
down_payment_type | string | no | percent | percent or amount
down_payment_flexible | boolean | no | false | allow the customer to choose their down payment within a specified range
down_payment_min | decimal | no | | min down payment percent or amount
down_payment_max | decimal | no | | max down payment percent or amount
term | integer | no | 3 | the length of the payment plan
term_units | string | no | months | type of units for the payment plan term. weeks, months, years, payments (a fixed number of payments), or date (pay by a date)
term_date | date | no | | final payment date when using term_units=date
term_flexible | boolean | no | false | allow the customer to choose their term within the specified range
term_min | integer | no | | the minimum term the customer can choose
term_max | integer | no | | the maximum term the customer can choose
frequency | integer | no | 1 | the frequency of scheduled payments
frequency_units | string | no | months | type of units for the payment frequency. days, weeks, months, days_month (for specific days of the month), rule (a [calendar rule](#calendar-rule-schedules)), or custom ([custom installments](#custom-installments))
frequency_days | array | no | | array of specific days of the month for payments, for example [1, 15] for payments on the 1st and 15th of the month
frequency_flexible | boolean | no | false | allow the customer to choose their payment frequency within the specified range
frequency_min | integer | no | | the minimum payment frequency the customer can choose
frequency_max | integer | no | | the maximum payment frequency the customer can choose
starts_auto | boolean | no | true | whether or not to automatically schedule the first installment relative to today's date
starts_date | string | no | | if starts_auto is false, the specified date will be the date of the first scheduled installment. For calendar rules, the date the rule starts from. YYYY-mm-dd
rrule | string | no | | calendar rule for the payment dates, required if frequency_units is rule. See [calendar rule schedules](#calendar-rule-schedules)
workday_roll | string | no | none | for calendar rules, where to move payments that fall on a weekend. none, following, preceding, or modified_following
workday_region | string | no | country of merchant | for calendar rules, 2 letter country code whose weekends workday_roll avoids
exdates | array | no | | for calendar rules, dates to skip, for example `["2027-02-28"]`
installments | array | no | | date and optional amount of each payment, required if frequency_units is custom. See [custom installments](#custom-installments)

When *frequency_units* is rule or custom, the term is set automatically and *term*, *term_units*, and *frequency* are not used.

## Preview a payment schedule

```shell
curl "https://partial.ly/api/payment_schedule/preview" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -X POST \
  --data '{"payment_plan_id": "71f98dc3-6d89-4e56-b14b-c0e27dac0158", "amount": 600, "frequency_units": "rule", "rrule": "FREQ=MONTHLY;BYMONTHDAY=-1;COUNT=4", "starts_date": "2027-01-01", "workday_roll": "modified_following", "exdates": ["2027-02-28"]}'
```

```javascript
// examples use the request library
// https://github.com/request/request
var request = require('request');

var options = {
  url: 'https://partial.ly/api/payment_schedule/preview',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: 'application/json',
    'Content-Type': 'application/json'
  },
  method: 'POST',
  json: true,
  body: {
    payment_plan_id: '71f98dc3-6d89-4e56-b14b-c0e27dac0158',
    amount: 600,
    frequency_units: 'rule',
    rrule: 'FREQ=MONTHLY;BYMONTHDAY=-1;COUNT=4',
    starts_date: '2027-01-01',
    workday_roll: 'modified_following',
    exdates: ['2027-02-28']
  }
};

request(options, function (error, response, body) {
  // asynchronous callback function
});
```

> The above command returns JSON structured like this:

```json
{
    "explanation": "last day of every month: 3 payments, from Friday January 29 2027 to Friday April 30 2027",
    "amount": 600,
    "down_payment_amount": 0,
    "currency": "USD",
    "installments": [
        {
            "date": "2027-01-29",
            "amount": 200
        },
        {
            "date": "2027-03-31",
            "amount": 200
        },
        {
            "date": "2027-04-30",
            "amount": 200
        }
    ],
    "warnings": [
        "Skipped 2027-02-28. Skipped dates count towards COUNT, so there are 3 payments instead of 4.",
        "Moved off the weekend: 2027-01-31 to 2027-01-29. Holidays are not taken into account."
    ]
}
```

Returns the installments that a [calendar rule](#calendar-rule-schedules) or [custom installments](#custom-installments) would create for a payment plan, without saving anything. Use it to check the dates and amounts before creating the payment schedule. Other types of payment schedules can't be previewed.

### HTTP Request

`POST /payment_schedule/preview`

### Parameters

Accepts the same parameters as [create a new payment schedule](#create-a-new-payment-schedule). *payment_plan_id*, *amount*, and either *rrule* or *installments* are required.

### Response

Name | Description
--------- | -----------
explanation | the payment schedule in words
amount | amount of the payment schedule
down_payment_amount | amount of the down payment
currency | currency of the payment plan
installments | the date and amount of each payment after the down payment
warnings | array of messages about dates that may not be what you expect, such as skipped or moved payments

## Calendar rule schedules

```json
{
    "payment_plan_id": "71f98dc3-6d89-4e56-b14b-c0e27dac0158",
    "amount": 600,
    "frequency_units": "rule",
    "rrule": "FREQ=MONTHLY;BYDAY=1MO;COUNT=4",
    "starts_date": "2027-01-01"
}
```

> The request above schedules 4 payments of 150, on the first Monday of each month: January 4, February 1, March 1, and April 5, 2027

Set *frequency_units* to `rule` to schedule payments with a calendar rule, such as the first Monday or the last day of every month. The rule is sent in the *rrule* parameter, using the iCalendar [RRULE format](https://datatracker.ietf.org/doc/html/rfc5545#section-3.3.10). The balance after the down payment is split evenly between the payments. These parameters can be used when creating or updating a payment schedule, and in the *payment_schedule* parameter when [creating a payment plan](#create-a-new-payment-plan). Offers don't support calendar rules.

Rule | Payments
--------- | -----------
`FREQ=MONTHLY;BYDAY=1MO;COUNT=6` | first Monday of every month, 6 times
`FREQ=MONTHLY;BYDAY=-1FR;COUNT=6` | last Friday of every month, 6 times
`FREQ=MONTHLY;BYMONTHDAY=-1;COUNT=6` | last day of every month, 6 times
`FREQ=WEEKLY;INTERVAL=2;BYDAY=FR;COUNT=8` | every other Friday, 8 times
`FREQ=MONTHLY;BYMONTHDAY=15;UNTIL=20271231` | the 15th of every month through December 31, 2027. Requires *starts_date*

A rule must meet these requirements:

- `FREQ` is `DAILY`, `WEEKLY`, `MONTHLY`, or `YEARLY`
- It has an end, either `COUNT` (the number of payments) or `UNTIL` (the last possible date)
- All payments are after today, with at most 60 payments over 5 years
- It only contains dates, so parts such as `BYHOUR` can't be used

<aside class="notice">
Months without the given day are skipped. For example, <code>BYMONTHDAY=31</code> has no payment in February or April. Use <code>BYMONTHDAY=-1</code> for the last day of every month.
</aside>

### When the rule starts

With a *starts_date*, the rule starts counting on that date and the payment dates are fixed. The *starts_date* returned is the first date the rule gives, which can be later than the one you sent.

Without a *starts_date*, the rule starts the day after the payment plan is opened, so the payment dates change until then.

### Moving payments off weekends

*workday_roll* sets what happens to payments that fall on a weekend. For example, for payments on a Saturday and on a Sunday at the end of the month:

workday_roll | Description | Sat Jan 2, 2027 | Sun Jan 31, 2027
--------- | ----------- | ----------- | -----------
none | keep the date. This is the default | Sat Jan 2 | Sun Jan 31
following | move to the next workday | Mon Jan 4 | Mon Feb 1
preceding | move to the previous workday | Fri Jan 1 | Fri Jan 29
modified_following | move to the next workday, or to the previous one if the next is in another month | Mon Jan 4 | Fri Jan 29

Weekends are those of the country in *workday_region*, which defaults to the country of your merchant account. Holidays are not taken into account. The request is rejected if moving payments would put two on the same day.

### Skipping dates

Send an array of dates in *exdates* to skip them. Skipped dates still count towards `COUNT`, so a rule with `COUNT=4` and one skipped date has 3 payments. The balance is split between the remaining payments.

## Custom installments

```json
{
    "payment_plan_id": "71f98dc3-6d89-4e56-b14b-c0e27dac0158",
    "amount": 750,
    "down_payment": 20,
    "down_payment_type": "percent",
    "frequency_units": "custom",
    "installments": [
        {"date": "2027-01-15", "amount": 100},
        {"date": "2027-02-01", "amount": 200},
        {"date": "2027-03-20", "amount": 300}
    ]
}
```

> The down payment is 20% of 750, or 150, so the installments must add up to 600. If they don't, an error is returned:

```json
{
    "message": "Invalid PaymentSchedule",
    "errors": [
        "Installments: add up to 601.00 but have to add up to 600.00, the amount of 750.00 minus a down payment of 150.00. They are 1.00 too high"
    ]
}
```

> To split the balance evenly between the dates, leave out the amounts:

```json
{
    "payment_plan_id": "71f98dc3-6d89-4e56-b14b-c0e27dac0158",
    "amount": 600,
    "frequency_units": "custom",
    "installments": [
        {"date": "2027-01-15"},
        {"date": "2027-02-01"},
        {"date": "2027-03-20"}
    ]
}
```

Set *frequency_units* to `custom` to choose the exact date, and optionally the amount, of each payment. These parameters can be used when creating or updating a payment schedule, and in the *payment_schedule* parameter when [creating a payment plan](#create-a-new-payment-plan). To set installments on plans created from an offer at checkout, see [custom installments at checkout](#custom-installments-at-checkout).

Each object in the *installments* array has these keys:

Parameter | Type | Required | Description
--------- | -----------  | -------- | ------
date | date | yes | date of the payment, YYYY-mm-dd
amount | decimal | no | amount of the payment

- Set an amount for every installment, or for none of them. Without amounts, the balance is split evenly
- Amounts must add up to the amount of the payment schedule minus the down payment, and each must be at least 2.00
- Every date must be after today and can only be used once, with at most 60 installments over 5 years

The payment plan must be opened before the first installment date. After that, [create a new payment schedule](#create-a-new-payment-schedule) with new dates first.

If the total changes before the payment plan is opened, for example when tax or shipping is added, the amounts are scaled to the new balance, keeping their proportions. The payment schedule's *custom_installments* are the installments you sent, while the amounts that will be charged are in the *installments* of the response. When amounts differ, *payment_amount* is the amount of the first installment.

## Add a contract signature

```shell
curl "https://partial.ly/api/payment_schedule/sign/64823d54-9d47-4cd9-9db0-b293294ca341" \
  -H "Authorization: Bearer your_api_key" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -X PUT \
  --data '{"term": 3}'
```

```javascript
// examples use the request library
// https://github.com/request/request
var request = require('request');

var options = {
  url: 'https://partial.ly/api/payment_schedule/sign/64823d54-9d47-4cd9-9db0-b293294ca341',
  headers: {
    Authorization: 'Bearer your_api_key',
    Accept: 'application/json',
    'Content-Type': 'application/json'
  },
  method: 'PUT',
  json: true,
  body: {
    contract_signature: 'John Doe'
  }
};

request(options, function (error, response, body) {
  // asynchronous callback function
});
```

> The above command returns JSON structured like this:

```json
{
    "term_units": "months",
    "term": 3,
    "starts_date": null,
    "starts_auto": true,
    "repay_by_date": "2019-03-21",
    "payment_amount": 256.25,
    "num_payments": 3,
    "inserted_at": "2018-12-21T22:01:18.623163",
    "id": "64823d54-9d47-4cd9-9db0-b293294ca341",
    "frequency_units": "months",
    "frequency": 1,
    "down_payment_amount": 256.25,
    "description": null,
    "contract_signed_date": null,
    "contract_signature": "John Doe",
    "contract_body": "By submitting your order and authorizing the charges on your card...",
    "balance": 768.75,
    "auto_process": true,
    "amount": 1025
}
```

Adds a signature for a payment plan contract which has not yet been signed. Use this when implementing your own checkout UI after the customer has submit the form and before confirming the payment intent with Stripe.

### HTTP request
`PUT /payment_schedule/sign/:id`

### Parameters

Parameter | Type | Required | Description
--------- | ----------- | ----------- | -----------
contract_signature | string | yes | the customer's signed name
ip_address | string | no | ip address of the customer, if not provided will default to ip address set on the payment plan
user_agent | string | no | user agent of customer's browser, if not provided will default to user agent set on the payment plan