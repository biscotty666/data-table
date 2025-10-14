# Joins in data.table


``` r
library(data.table)
```

# Define example data

Defining a data.table where each product is represented by a row with
some qualities, but leaving one product without id to show how the
framework deals with missing values.

``` r
Products <- data.table(
  id = c(1:4,
         NA_integer_),
  name = c("banana",
           "carrots",
           "popcorn",
           "soda",
           "toothpaste"),
  price = c(0.63,
            0.89,
            2.99,
            1.49,
            2.99),
  unit = c("unit",
           "lb",
           "unit",
           "ounce",
           "unit"),
  type = c(rep("natural", 2L),
           rep("processed", 3L))
)
Products
```

          id       name price   unit      type
       <int>     <char> <num> <char>    <char>
    1:     1     banana  0.63   unit   natural
    2:     2    carrots  0.89     lb   natural
    3:     3    popcorn  2.99   unit processed
    4:     4       soda  1.49  ounce processed
    5:    NA toothpaste  2.99   unit processed

Defining a data.table showing the proportion of taxes to be applied for
processed products based on their units.

``` r
NewTax <- data.table(
  unit = c("unit", "ounce"),
  type = "processed",
  tax_prop = c(0.65, 0.20)
)
NewTax
```

         unit      type tax_prop
       <char>    <char>    <num>
    1:   unit processed     0.65
    2:  ounce processed     0.20

Defining a data.table simulating the products received every Monday with
a product_id that is not present in the Products table.

``` r
set.seed(2156)

ProductReceived <- data.table(
  id = 1:10,
  date = seq(from = as.IDate("2024-01-08"), length.out = 10L, by = "week"),
  product_id = sample(c(NA_integer_, 1:3, 6L), size = 10L, replace = TRUE),
  count = sample(c(50L, 100L, 150L), size = 10L, replace = TRUE)
)
ProductReceived
```

           id       date product_id count
        <int>     <IDat>      <int> <int>
     1:     1 2024-01-08         NA   150
     2:     2 2024-01-15          1   100
     3:     3 2024-01-22          6   100
     4:     4 2024-01-29          1   150
     5:     5 2024-02-05          2    50
     6:     6 2024-02-12          1   150
     7:     7 2024-02-19          2   150
     8:     8 2024-02-26          2   100
     9:     9 2024-03-04          1   100
    10:    10 2024-03-11          3   150

Define a data.table to show some sales that can take place on weekdays
with another product_id that is not present in the Products table.

``` r
sample_date <- function(from, to, size, ...){
  all_days <- seq(from = from, to = to, by = "day")
  weekdays <- all_days[wday(all_days) %in% 2:6]
  days_sample <- sample(weekdays, size, ...)
  sort(days_sample)
}

set.seed(5415)

ProductSales <- data.table(
  id = 1:10,
  date = ProductReceived[, sample_date(min(date), max(date), 10L)],
  product_id = sample(c(1:3, 7L), size = 10L, replace = T),
  count = sample(c(50L, 100L, 150L), size = 10L, replace = T)
)
ProductSales
```

           id       date product_id count
        <int>     <IDat>      <int> <int>
     1:     1 2024-01-08          7    50
     2:     2 2024-01-11          2   150
     3:     3 2024-01-18          1    50
     4:     4 2024-01-25          1   100
     5:     5 2024-01-26          3   100
     6:     6 2024-02-02          3   150
     7:     7 2024-02-06          2   150
     8:     8 2024-02-15          7   150
     9:     9 2024-02-27          1   150
    10:    10 2024-03-08          1    50

# Equi joins

    x[i, on, nomatch]
    | |  |   |
    | |  |   \__ If NULL only returns rows linked in x and i tables
    | |  \____ a character vector or list defining match logic
    | \_____ primary data.table, list or data.frame
    \____ secondary data.table

## Right join

Get details on products received

``` r
Products[ProductReceived,
         on = c(id = "product_id")]
```

           id       name price   unit      type  i.id       date count
        <int>     <char> <num> <char>    <char> <int>     <IDat> <int>
     1:    NA toothpaste  2.99   unit processed     1 2024-01-08   150
     2:     1     banana  0.63   unit   natural     2 2024-01-15   100
     3:     6       <NA>    NA   <NA>      <NA>     3 2024-01-22   100
     4:     1     banana  0.63   unit   natural     4 2024-01-29   150
     5:     2    carrots  0.89     lb   natural     5 2024-02-05    50
     6:     1     banana  0.63   unit   natural     6 2024-02-12   150
     7:     2    carrots  0.89     lb   natural     7 2024-02-19   150
     8:     2    carrots  0.89     lb   natural     8 2024-02-26   100
     9:     1     banana  0.63   unit   natural     9 2024-03-04   100
    10:     3    popcorn  2.99   unit processed    10 2024-03-11   150

Note that the NA values in each table matched.

Join with list agrument

``` r
Products[ProductReceived, on = .(id = product_id)]
```

           id       name price   unit      type  i.id       date count
        <int>     <char> <num> <char>    <char> <int>     <IDat> <int>
     1:    NA toothpaste  2.99   unit processed     1 2024-01-08   150
     2:     1     banana  0.63   unit   natural     2 2024-01-15   100
     3:     6       <NA>    NA   <NA>      <NA>     3 2024-01-22   100
     4:     1     banana  0.63   unit   natural     4 2024-01-29   150
     5:     2    carrots  0.89     lb   natural     5 2024-02-05    50
     6:     1     banana  0.63   unit   natural     6 2024-02-12   150
     7:     2    carrots  0.89     lb   natural     7 2024-02-19   150
     8:     2    carrots  0.89     lb   natural     8 2024-02-26   100
     9:     1     banana  0.63   unit   natural     9 2024-03-04   100
    10:     3    popcorn  2.99   unit processed    10 2024-03-11   150

### Natural join

``` r
ProductsChangedName <- setnames(copy(Products), "id", "product_id")
ProductsChangedName[ProductReceived, on = .NATURAL]
```

        product_id       name price   unit      type    id       date count
             <int>     <char> <num> <char>    <char> <int>     <IDat> <int>
     1:         NA toothpaste  2.99   unit processed     1 2024-01-08   150
     2:          1     banana  0.63   unit   natural     2 2024-01-15   100
     3:          6       <NA>    NA   <NA>      <NA>     3 2024-01-22   100
     4:          1     banana  0.63   unit   natural     4 2024-01-29   150
     5:          2    carrots  0.89     lb   natural     5 2024-02-05    50
     6:          1     banana  0.63   unit   natural     6 2024-02-12   150
     7:          2    carrots  0.89     lb   natural     7 2024-02-19   150
     8:          2    carrots  0.89     lb   natural     8 2024-02-26   100
     9:          1     banana  0.63   unit   natural     9 2024-03-04   100
    10:          3    popcorn  2.99   unit processed    10 2024-03-11   150

### Keyed join

``` r
ProductsKeyed <- setkey(copy(Products), id)
ProductReceivedKeyed <- setkey(copy(ProductReceived), product_id)
ProductsKeyed[ProductReceivedKeyed]
```

    Key: <id>
           id       name price   unit      type  i.id       date count
        <int>     <char> <num> <char>    <char> <int>     <IDat> <int>
     1:    NA toothpaste  2.99   unit processed     1 2024-01-08   150
     2:     1     banana  0.63   unit   natural     2 2024-01-15   100
     3:     1     banana  0.63   unit   natural     4 2024-01-29   150
     4:     1     banana  0.63   unit   natural     6 2024-02-12   150
     5:     1     banana  0.63   unit   natural     9 2024-03-04   100
     6:     2    carrots  0.89     lb   natural     5 2024-02-05    50
     7:     2    carrots  0.89     lb   natural     7 2024-02-19   150
     8:     2    carrots  0.89     lb   natural     8 2024-02-26   100
     9:     3    popcorn  2.99   unit processed    10 2024-03-11   150
    10:     6       <NA>    NA   <NA>      <NA>     3 2024-01-22   100

### Operations after joining

Most of the time after a join is complete we need to make some
additional transformations. To make so we have the following
alternatives:

- Chaining a new instruction by adding a pair of brakes \[\].
- Passing a list with the columns that we want to keep or create to the
  j argument.

Our recommendation is to use the second alternative if possible, as it
is faster and uses less memory than the first one.

``` r
Products[
  ProductReceived,
  on = c("id" = "product_id"),
  j = .(product_id = x.id,
        name = x.name,
        price,
        received_ed = i.id,
        date = i.date,
        count,
        total_value = price * count)
]
```

        product_id       name price received_ed       date count total_value
             <int>     <char> <num>       <int>     <IDat> <int>       <num>
     1:         NA toothpaste  2.99           1 2024-01-08   150       448.5
     2:          1     banana  0.63           2 2024-01-15   100        63.0
     3:         NA       <NA>    NA           3 2024-01-22   100          NA
     4:          1     banana  0.63           4 2024-01-29   150        94.5
     5:          2    carrots  0.89           5 2024-02-05    50        44.5
     6:          1     banana  0.63           6 2024-02-12   150        94.5
     7:          2    carrots  0.89           7 2024-02-19   150       133.5
     8:          2    carrots  0.89           8 2024-02-26   100        89.0
     9:          1     banana  0.63           9 2024-03-04   100        63.0
    10:          3    popcorn  2.99          10 2024-03-11   150       448.5

### Summarizing

``` r
dt1 <- ProductReceived[
  Products, on = c("product_id" = "id"),
  by = .EACHI,
  j = .(total_value_received = sum(price * count))
]
dt1
```

       product_id total_value_received
            <int>                <num>
    1:          1                315.0
    2:          2                267.0
    3:          3                448.5
    4:          4                   NA
    5:         NA                448.5

With chaining, not preferred.

``` r
dt2 <- ProductReceived[
  Products, on = c("product_id" = "id"),
][, .(total_value_received = sum(price * count)),
  by = "product_id"
]
identical(dt1, dt2)
```

    [1] TRUE

### Joining based on several columns

``` r
NewTax[Products, on = c("unit", "type")]
```

         unit      type tax_prop    id       name price
       <char>    <char>    <num> <int>     <char> <num>
    1:   unit   natural       NA     1     banana  0.63
    2:     lb   natural       NA     2    carrots  0.89
    3:   unit processed     0.65     3    popcorn  2.99
    4:  ounce processed     0.20     4       soda  1.49
    5:   unit processed     0.65    NA toothpaste  2.99

## Inner join

To perform this operation we just need to add nomatch = NULL or nomatch
= 0 to any of the prior join operations to return the same results.

``` r
Products[ProductReceived,
         on = c("id" = "product_id"),
         nomatch = NULL]
```

          id       name price   unit      type  i.id       date count
       <int>     <char> <num> <char>    <char> <int>     <IDat> <int>
    1:    NA toothpaste  2.99   unit processed     1 2024-01-08   150
    2:     1     banana  0.63   unit   natural     2 2024-01-15   100
    3:     1     banana  0.63   unit   natural     4 2024-01-29   150
    4:     2    carrots  0.89     lb   natural     5 2024-02-05    50
    5:     1     banana  0.63   unit   natural     6 2024-02-12   150
    6:     2    carrots  0.89     lb   natural     7 2024-02-19   150
    7:     2    carrots  0.89     lb   natural     8 2024-02-26   100
    8:     1     banana  0.63   unit   natural     9 2024-03-04   100
    9:     3    popcorn  2.99   unit processed    10 2024-03-11   150

``` r
ProductReceived[Products,
                on = .(product_id = id),
                nomatch = NULL]
```

          id       date product_id count       name price   unit      type
       <int>     <IDat>      <int> <int>     <char> <num> <char>    <char>
    1:     2 2024-01-15          1   100     banana  0.63   unit   natural
    2:     4 2024-01-29          1   150     banana  0.63   unit   natural
    3:     6 2024-02-12          1   150     banana  0.63   unit   natural
    4:     9 2024-03-04          1   100     banana  0.63   unit   natural
    5:     5 2024-02-05          2    50    carrots  0.89     lb   natural
    6:     7 2024-02-19          2   150    carrots  0.89     lb   natural
    7:     8 2024-02-26          2   100    carrots  0.89     lb   natural
    8:    10 2024-03-11          3   150    popcorn  2.99   unit processed
    9:     1 2024-01-08         NA   150 toothpaste  2.99   unit processed

## Not join

Keep only rows that don’t match

``` r
Products[!ProductReceived,
         on = c("id" = "product_id")]
```

          id   name price   unit      type
       <int> <char> <num> <char>    <char>
    1:     4   soda  1.49  ounce processed

This method extracts only the rows that match any row in a second table,
without combining the columns of the tables.

``` r
SubsetRows <- Products[
  ProductReceived,
  on = .(id = product_id),
  nomatch = NULL,
  which = TRUE
]
SubsetRowsSorted <- sort(unique(SubsetRows))
Products[SubsetRowsSorted]
```

          id       name price   unit      type
       <int>     <char> <num> <char>    <char>
    1:     1     banana  0.63   unit   natural
    2:     2    carrots  0.89     lb   natural
    3:     3    popcorn  2.99   unit processed
    4:    NA toothpaste  2.99   unit processed

## Left join

Just change the order of the tables and on argument

``` r
ProductReceived[Products,
                on = .(product_id = id)]
```

           id       date product_id count       name price   unit      type
        <int>     <IDat>      <int> <int>     <char> <num> <char>    <char>
     1:     2 2024-01-15          1   100     banana  0.63   unit   natural
     2:     4 2024-01-29          1   150     banana  0.63   unit   natural
     3:     6 2024-02-12          1   150     banana  0.63   unit   natural
     4:     9 2024-03-04          1   100     banana  0.63   unit   natural
     5:     5 2024-02-05          2    50    carrots  0.89     lb   natural
     6:     7 2024-02-19          2   150    carrots  0.89     lb   natural
     7:     8 2024-02-26          2   100    carrots  0.89     lb   natural
     8:    10 2024-03-11          3   150    popcorn  2.99   unit processed
     9:    NA       <NA>          4    NA       soda  1.49  ounce processed
    10:     1 2024-01-08         NA   150 toothpaste  2.99   unit processed

### Joining after chaining

``` r
NewTax[Products,
       on = .(unit, type)
       ][, ProductReceived[.SD,
                           on = .(product_id = id)],
         .SDcols = !c("unit", "type")]
```

           id       date product_id count tax_prop       name price
        <int>     <IDat>      <int> <int>    <num>     <char> <num>
     1:     2 2024-01-15          1   100       NA     banana  0.63
     2:     4 2024-01-29          1   150       NA     banana  0.63
     3:     6 2024-02-12          1   150       NA     banana  0.63
     4:     9 2024-03-04          1   100       NA     banana  0.63
     5:     5 2024-02-05          2    50       NA    carrots  0.89
     6:     7 2024-02-19          2   150       NA    carrots  0.89
     7:     8 2024-02-26          2   100       NA    carrots  0.89
     8:    10 2024-03-11          3   150     0.65    popcorn  2.99
     9:    NA       <NA>          4    NA     0.20       soda  1.49
    10:     1 2024-01-08         NA   150     0.65 toothpaste  2.99

## Many to many join

use `allow_cartesion = TRUE`

Simulate data: ProductReceived and ProductSales both have 4 rows for
product_id == 1L.

``` r
ProductReceived[product_id == 1L]
```

          id       date product_id count
       <int>     <IDat>      <int> <int>
    1:     2 2024-01-15          1   100
    2:     4 2024-01-29          1   150
    3:     6 2024-02-12          1   150
    4:     9 2024-03-04          1   100

``` r
ProductSales[product_id == 1L]
```

          id       date product_id count
       <int>     <IDat>      <int> <int>
    1:     3 2024-01-18          1    50
    2:     4 2024-01-25          1   100
    3:     9 2024-02-27          1   150
    4:    10 2024-03-08          1    50

``` r
ProductReceived[ProductSales[.(1L),
                             on = "product_id",
                             nomatch = NULL],
                on = "product_id",
                allow.cartesian = TRUE]
```

           id       date product_id count  i.id     i.date i.count
        <int>     <IDat>      <int> <int> <int>     <IDat>   <int>
     1:     2 2024-01-15          1   100     3 2024-01-18      50
     2:     4 2024-01-29          1   150     3 2024-01-18      50
     3:     6 2024-02-12          1   150     3 2024-01-18      50
     4:     9 2024-03-04          1   100     3 2024-01-18      50
     5:     2 2024-01-15          1   100     4 2024-01-25     100
     6:     4 2024-01-29          1   150     4 2024-01-25     100
     7:     6 2024-02-12          1   150     4 2024-01-25     100
     8:     9 2024-03-04          1   100     4 2024-01-25     100
     9:     2 2024-01-15          1   100     9 2024-02-27     150
    10:     4 2024-01-29          1   150     9 2024-02-27     150
    11:     6 2024-02-12          1   150     9 2024-02-27     150
    12:     9 2024-03-04          1   100     9 2024-02-27     150
    13:     2 2024-01-15          1   100    10 2024-03-08      50
    14:     4 2024-01-29          1   150    10 2024-03-08      50
    15:     6 2024-02-12          1   150    10 2024-03-08      50
    16:     9 2024-03-04          1   100    10 2024-03-08      50

Apply to all products

``` r
ProductReceived[ProductSales,
                on = "product_id",
                allow.cartesian = T]
```

           id       date product_id count  i.id     i.date i.count
        <int>     <IDat>      <int> <int> <int>     <IDat>   <int>
     1:    NA       <NA>          7    NA     1 2024-01-08      50
     2:     5 2024-02-05          2    50     2 2024-01-11     150
     3:     7 2024-02-19          2   150     2 2024-01-11     150
     4:     8 2024-02-26          2   100     2 2024-01-11     150
     5:     2 2024-01-15          1   100     3 2024-01-18      50
     6:     4 2024-01-29          1   150     3 2024-01-18      50
     7:     6 2024-02-12          1   150     3 2024-01-18      50
     8:     9 2024-03-04          1   100     3 2024-01-18      50
     9:     2 2024-01-15          1   100     4 2024-01-25     100
    10:     4 2024-01-29          1   150     4 2024-01-25     100
    11:     6 2024-02-12          1   150     4 2024-01-25     100
    12:     9 2024-03-04          1   100     4 2024-01-25     100
    13:    10 2024-03-11          3   150     5 2024-01-26     100
    14:    10 2024-03-11          3   150     6 2024-02-02     150
    15:     5 2024-02-05          2    50     7 2024-02-06     150
    16:     7 2024-02-19          2   150     7 2024-02-06     150
    17:     8 2024-02-26          2   100     7 2024-02-06     150
    18:    NA       <NA>          7    NA     8 2024-02-15     150
    19:     2 2024-01-15          1   100     9 2024-02-27     150
    20:     4 2024-01-29          1   150     9 2024-02-27     150
    21:     6 2024-02-12          1   150     9 2024-02-27     150
    22:     9 2024-03-04          1   100     9 2024-02-27     150
    23:     2 2024-01-15          1   100    10 2024-03-08      50
    24:     4 2024-01-29          1   150    10 2024-03-08      50
    25:     6 2024-02-12          1   150    10 2024-03-08      50
    26:     9 2024-03-04          1   100    10 2024-03-08      50
           id       date product_id count  i.id     i.date i.count

### Select one match

``` r
ProductReceived[ProductSales[product_id == 1L],
                on = .(product_id),
                allow.cartesian = TRUE,
                mult = "first"]
```

          id       date product_id count  i.id     i.date i.count
       <int>     <IDat>      <int> <int> <int>     <IDat>   <int>
    1:     2 2024-01-15          1   100     3 2024-01-18      50
    2:     2 2024-01-15          1   100     4 2024-01-25     100
    3:     2 2024-01-15          1   100     9 2024-02-27     150
    4:     2 2024-01-15          1   100    10 2024-03-08      50

``` r
ProductReceived[ProductSales[product_id == 1L],
                on = .(product_id),
                allow.cartesian = TRUE,
                mult = "last"]
```

          id       date product_id count  i.id     i.date i.count
       <int>     <IDat>      <int> <int> <int>     <IDat>   <int>
    1:     9 2024-03-04          1   100     3 2024-01-18      50
    2:     9 2024-03-04          1   100     4 2024-01-25     100
    3:     9 2024-03-04          1   100     9 2024-02-27     150
    4:     9 2024-03-04          1   100    10 2024-03-08      50

### Cross join

All possible row cominations, regardless of the id column.

To do so, create a temporary column in both tables with a constant.

``` r
ProductsTempId <- copy(Products)[, temp_id := 1L]
AllProductsMix <- 
  ProductsTempId[ProductsTempId,
                 on = "temp_id",
                 allow.cartesian = T]
AllProductsMix[, temp_id := NULL]
AllProductsMix[, -c("type", "i.type")]
```

           id       name price   unit  i.id     i.name i.price i.unit
        <int>     <char> <num> <char> <int>     <char>   <num> <char>
     1:     1     banana  0.63   unit     1     banana    0.63   unit
     2:     2    carrots  0.89     lb     1     banana    0.63   unit
     3:     3    popcorn  2.99   unit     1     banana    0.63   unit
     4:     4       soda  1.49  ounce     1     banana    0.63   unit
     5:    NA toothpaste  2.99   unit     1     banana    0.63   unit
     6:     1     banana  0.63   unit     2    carrots    0.89     lb
     7:     2    carrots  0.89     lb     2    carrots    0.89     lb
     8:     3    popcorn  2.99   unit     2    carrots    0.89     lb
     9:     4       soda  1.49  ounce     2    carrots    0.89     lb
    10:    NA toothpaste  2.99   unit     2    carrots    0.89     lb
    11:     1     banana  0.63   unit     3    popcorn    2.99   unit
    12:     2    carrots  0.89     lb     3    popcorn    2.99   unit
    13:     3    popcorn  2.99   unit     3    popcorn    2.99   unit
    14:     4       soda  1.49  ounce     3    popcorn    2.99   unit
    15:    NA toothpaste  2.99   unit     3    popcorn    2.99   unit
    16:     1     banana  0.63   unit     4       soda    1.49  ounce
    17:     2    carrots  0.89     lb     4       soda    1.49  ounce
    18:     3    popcorn  2.99   unit     4       soda    1.49  ounce
    19:     4       soda  1.49  ounce     4       soda    1.49  ounce
    20:    NA toothpaste  2.99   unit     4       soda    1.49  ounce
    21:     1     banana  0.63   unit    NA toothpaste    2.99   unit
    22:     2    carrots  0.89     lb    NA toothpaste    2.99   unit
    23:     3    popcorn  2.99   unit    NA toothpaste    2.99   unit
    24:     4       soda  1.49  ounce    NA toothpaste    2.99   unit
    25:    NA toothpaste  2.99   unit    NA toothpaste    2.99   unit
           id       name price   unit  i.id     i.name i.price i.unit

## Full Join

Don’t remove any rows.

``` r
merge(x = Products,
      y = ProductReceived,
      by.x = "id", by.y = "product_id",
      all = T, sort = F)
```

           id       name price   unit      type  id.y       date count
        <int>     <char> <num> <char>    <char> <int>     <IDat> <int>
     1:     1     banana  0.63   unit   natural     2 2024-01-15   100
     2:     1     banana  0.63   unit   natural     4 2024-01-29   150
     3:     1     banana  0.63   unit   natural     6 2024-02-12   150
     4:     1     banana  0.63   unit   natural     9 2024-03-04   100
     5:     2    carrots  0.89     lb   natural     5 2024-02-05    50
     6:     2    carrots  0.89     lb   natural     7 2024-02-19   150
     7:     2    carrots  0.89     lb   natural     8 2024-02-26   100
     8:     3    popcorn  2.99   unit processed    10 2024-03-11   150
     9:     4       soda  1.49  ounce processed    NA       <NA>    NA
    10:    NA toothpaste  2.99   unit processed     1 2024-01-08   150
    11:     6       <NA>    NA   <NA>      <NA>     3 2024-01-22   100

# Non-equi join

Joining on other than equality, eg. nearest match or value ranges.

``` r
ProductSalesProd2 <- ProductSales[product_id == 2L]
ProductReceivedProd2 <- ProductReceived[product_id == 2L]
```

Find products received before a sales date.

``` r
ProductReceivedProd2[ProductSalesProd2,
                     on = "product_id",
                     allow.cartesian = T
                    ][date < i.date]
```

          id       date product_id count  i.id     i.date i.count
       <int>     <IDat>      <int> <int> <int>     <IDat>   <int>
    1:     5 2024-02-05          2    50     7 2024-02-06     150

This way uses a right join, and so produces all sales rows with NAs if
they don’ match. It also omits the i.date column.

``` r
ProductReceivedProd2[ProductSalesProd2,
                     on = list(product_id, date < date)]
```

          id       date product_id count  i.id i.count
       <int>     <IDat>      <int> <int> <int>   <int>
    1:    NA 2024-01-11          2    NA     2     150
    2:     5 2024-02-06          2    50     7     150

To avoid this, use nomatch

``` r
ProductReceivedProd2[ProductSalesProd2,
                     on = list(product_id, date < date),
                     nomatch = NULL]
```

          id       date product_id count  i.id i.count
       <int>     <IDat>      <int> <int> <int>   <int>
    1:     5 2024-02-06          2    50     7     150

# Rolling join

Useful for timeseries and timestamps, allows for non-exact matching. For
example, in financial data, you might use a rolling join to assign the
most recent stock price to each transaction, even if the price updates
and transactions don’t occur at the exact same times.

In our supermarket example, we can use a rolling join to match sales
with the most recent product information.

Let’s assume that the price for Bananas and Carrots changes at the first
date of each month.

``` r
ProductPriceHistory <- data.table(
  product_id = rep(1:2, each = 3),
  date = rep(as.IDate(c("2024-01-01", "2024-02-01", "2024-03-01")),2),
  price = c(0.59, 0.63, 0.65,
            0.79, 0.89, 0.99)
)
ProductPriceHistory
```

       product_id       date price
            <int>     <IDat> <num>
    1:          1 2024-01-01  0.59
    2:          1 2024-02-01  0.63
    3:          1 2024-03-01  0.65
    4:          2 2024-01-01  0.79
    5:          2 2024-02-01  0.89
    6:          2 2024-03-01  0.99

Right join with price based on date

``` r
ProductPriceHistory[ProductSales,
                    on = .(product_id, date),
                    roll = TRUE,
                    j = .(product_id, date, count, price)]
```

        product_id       date count price
             <int>     <IDat> <int> <num>
     1:          7 2024-01-08    50    NA
     2:          2 2024-01-11   150  0.79
     3:          1 2024-01-18    50  0.59
     4:          1 2024-01-25   100  0.59
     5:          3 2024-01-26   100    NA
     6:          3 2024-02-02   150    NA
     7:          2 2024-02-06   150  0.89
     8:          7 2024-02-15   150    NA
     9:          1 2024-02-27   150  0.63
    10:          1 2024-03-08    50  0.65

Only show matches

``` r
ProductPriceHistory[ProductSales,
                    on = .(product_id, date),
                    roll = TRUE,
                    nomatch = NULL,
                    j = .(product_id, date, count, price)]
```

       product_id       date count price
            <int>     <IDat> <int> <num>
    1:          2 2024-01-11   150  0.79
    2:          1 2024-01-18    50  0.59
    3:          1 2024-01-25   100  0.59
    4:          2 2024-02-06   150  0.89
    5:          1 2024-02-27   150  0.63
    6:          1 2024-03-08    50  0.65

# Joining speed

## Subsets as joins

For example, to filter dates where the market received 100 units of
bananas (product_id = 1) or popcorn (product_id = 3) we can use the
following:

``` r
ProductReceived[list(c(1L, 3L), 100L),
                on = c("product_id", "count"),
                nomatch = NULL]
```

          id       date product_id count
       <int>     <IDat>      <int> <int>
    1:     2 2024-01-15          1   100
    2:     9 2024-03-04          1   100

Or exclude these

``` r
ProductReceived[!list(c(1L, 3L), 100L),
                on = c("product_id", "count")]
```

          id       date product_id count
       <int>     <IDat>      <int> <int>
    1:     1 2024-01-08         NA   150
    2:     3 2024-01-22          6   100
    3:     4 2024-01-29          1   150
    4:     5 2024-02-05          2    50
    5:     6 2024-02-12          1   150
    6:     7 2024-02-19          2   150
    7:     8 2024-02-26          2   100
    8:    10 2024-03-11          3   150

If it is a single character column, can omit `list()`

``` r
Products[c("banana", "popcorn"), on = "name", nomatch = NULL]
```

          id    name price   unit      type
       <int>  <char> <num> <char>    <char>
    1:     1  banana  0.63   unit   natural
    2:     3 popcorn  2.99   unit processed

``` r
Products[!"popcorn", on = "name"]
```

          id       name price   unit      type
       <int>     <char> <num> <char>    <char>
    1:     1     banana  0.63   unit   natural
    2:     2    carrots  0.89     lb   natural
    3:     4       soda  1.49  ounce processed
    4:    NA toothpaste  2.99   unit processed

## Update by reference

Update Products with latest price.

``` r
copy(Products)[ProductPriceHistory,
               on = .(id = product_id),
               j = `:=`(price = tail(i.price, 1),
                        last_update = tail(i.date, 1)),
               by = .EACHI][]
```

          id       name price   unit      type last_update
       <int>     <char> <num> <char>    <char>      <IDat>
    1:     1     banana  0.65   unit   natural  2024-03-01
    2:     2    carrots  0.99     lb   natural  2024-03-01
    3:     3    popcorn  2.99   unit processed        <NA>
    4:     4       soda  1.49  ounce processed        <NA>
    5:    NA toothpaste  2.99   unit processed        <NA>

The by = .EACHI ensures that the tail function is applied for each
product in ProductPriceHistory
