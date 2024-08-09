> Summary
> This documentation page provides a clear and detailed description of the expected JSON schema for a POST request to add a new income record. It includes a description of each field, an example of the request, and possible responses.


<!--StartFragment-->
Field Name | Type | Description
-- | -- | --
inputId | Integer | The unique identifier for the input record.
inputDate | String | The date and time of the income record, formatted as "MM/DD/YYYY HH:mm:ss".
state | Integer | The current state of the income record. This could be an enum or a status code.
incomeForm | Integer | The type of income form. This references a code or ID from the PaymentType table.
tipForm | Integer | The type of tip form. This references a code or ID from the PaymentType table.
concept | String | A brief description or concept associated with the income (e.g., "cena 1 persona").
description | String | A detailed description of the income (e.g., "hot cakes").
incomeAmount | Float | The amount of income recorded.
tipAmount | Float | The amount of tip included in the income record
<!--EndFragment-->


<!--EndFragment-->
</body>
</html>




