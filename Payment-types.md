Summary
> Table Name: PaymentType

> Purpose: Stores identifiers and titles for different payment methods.

> Columns: id_payment (INT), title (VARCHAR).

> Usage: Normalizes payment method data across the system.

## Table description

<!--StartFragment-->
Column Name | Data Type | Description
-- | -- | --
id_payment | INT | The unique identifier for the payment method.
title | VARCHAR | The name of the payment method.

<!--EndFragment-->

## Table codes

<!--StartFragment-->
id_payment | title
-- | --
0 | bank
1 | cash
2 | credit_card
3 | debit_card
4 | transfer
5 | other

<!--EndFragment-->
