# Useful DAX

> [!IMPORTANT]
> #### Generate Margin
> `Margin % = DIVIDE([Profit], [Total Sales])`  <br> <br>

> [!TIP] 
> #### Generate Date Table
> `Date = CALENDAR(DATE(2024, 1, 1), DATE(2025, 12, 31))`  <br> <br>

> [!NOTE]
> #### Generate Margin per unit
> `Margin per Unit = Products[UnitPrice] - Products[UnitCost]`  <br> <br>

> [!TIP]
> #### Calculate Price using different table
> `Amount = Sales[Quantity] * RELATED(Products[UnitPrice])`  <br> <br>

> [!TIP]
> #### Get Customer Last Purchase Date
> ```
> Last Purchase Date = 
> MAXX(RELATEDTABLE('Internet Sales'),
> 'Internet Sales'[Order Date])
> ```

> [!TIP]
> #### Calculate Age Range
> ```
> Age Range = 
> IF(Contact[Age]>=75,"75+",
> IF(Contact[Age] >= 50,"50-75",
> IF(Contact[Age] >=40, "40-50",
> IF(Contact[Age] >=10,"10-40",
> "under 10"
> ))))
> ```
