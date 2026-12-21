# Useful DAX


> [!IMPORTANT]
> #### Generate Margin
> `Margin % = DIVIDE([Profit], [Total Sales])`  <br> <br>
>
> ---
> #### Generate Date Table
> `Date = CALENDAR(DATE(2024, 1, 1), DATE(2025, 12, 31))`  <br> <br>
> 
> ---
> #### Generate Margin per unit
> `Margin per Unit = Products[UnitPrice] - Products[UnitCost]`  <br> <br>
> 
> ---
> #### Calculate Price using different table
> `Amount = Sales[Quantity] * RELATED(Products[UnitPrice])`  <br> <br>
> 
