# XL.Invoices

User Story: Invoice Total Calculation

Title: Calculate total invoice value based on subtotal and invoice item type

As a user of the invoicing system,
I want the system to calculate the total value of an invoice based on the subtotal amount and the type of invoice item,
so that the correct tax is applied automatically depending on the item type.

Acceptance Criteria:

The system must accept the following inputs:

subtotal (decimal/float): The base price of the invoice item before tax.

invoice_item_type (string): The type of the invoice item, which must be either "article" or "service".

The system must validate the invoice_item_type input:

If the value is not "article" or "service", the system should return an error indicating an invalid item type.

The system must apply tax rates based on the item type:

For "article", apply a tax rate of 23%.

For "service", apply a tax rate of 8%.

The system must calculate the total invoice value using the formula:

total = subtotal + (subtotal * tax_rate)

The system must return the total value as a decimal/float rounded to two decimal places.

If the subtotal is negative or zero, the system should return an error indicating invalid subtotal amount.
