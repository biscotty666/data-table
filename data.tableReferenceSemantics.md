# Reference Semantics


``` r
library(data.table)
library(magrittr)
```

``` r
flights <- fread("data/flights14.csv")
flights
```

             year month   day dep_delay arr_delay carrier origin   dest air_time
            <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
         1:  2014     1     1        14        13      AA    JFK    LAX      359
         2:  2014     1     1        -3        13      AA    JFK    LAX      363
         3:  2014     1     1         2         9      AA    JFK    LAX      351
         4:  2014     1     1        -8       -26      AA    LGA    PBI      157
         5:  2014     1     1         2         1      AA    JFK    LAX      350
        ---                                                                     
    253312:  2014    10    31         1       -30      UA    LGA    IAH      201
    253313:  2014    10    31        -5       -14      UA    EWR    IAH      189
    253314:  2014    10    31        -8        16      MQ    LGA    RDU       83
    253315:  2014    10    31        -4        15      MQ    LGA    DTW       75
    253316:  2014    10    31        -5         1      MQ    LGA    SDF      110
            distance  hour
               <int> <int>
         1:     2475     9
         2:     2475    11
         3:     2475    19
         4:     1035     7
         5:     2475    13
        ---               
    253312:     1416    14
    253313:     1400     8
    253314:      431    11
    253315:      502    11
    253316:      659     8

# Add/update/delete colums by reference

Modifies in-place

``` r
flights[, `:=`(speed = distance / (air_time/60),
               delay = arr_delay + dep_delay)]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour    speed delay
          <int> <int>    <num> <int>
    1:     2475     9 413.6490    27
    2:     2475    11 409.0909    10
    3:     2475    19 423.0769    11
    4:     1035     7 395.5414   -34
    5:     2475    13 424.2857     3
    6:     2454    18 434.3363     4

Alternatively

``` r
flights <- fread("data/flights14.csv")
flights[, c("speed", "delay") := list(distance/(air_time / 60),
                                      arr_delay + dep_delay)]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour    speed delay
          <int> <int>    <num> <int>
    1:     2475     9 413.6490    27
    2:     2475    11 409.0909    10
    3:     2475    19 423.0769    11
    4:     1035     7 395.5414   -34
    5:     2475    13 424.2857     3
    6:     2454    18 434.3363     4

## Conditionally update rows by reference

``` r
flights[, sort(unique(hour))]
```

     [1]  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24

``` r
flights[hour == 24L, hour := 0L]
flights[hour == 24L, hour := 0L][]
```

    Index: <hour>
             year month   day dep_delay arr_delay carrier origin   dest air_time
            <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
         1:  2014     1     1        14        13      AA    JFK    LAX      359
         2:  2014     1     1        -3        13      AA    JFK    LAX      363
         3:  2014     1     1         2         9      AA    JFK    LAX      351
         4:  2014     1     1        -8       -26      AA    LGA    PBI      157
         5:  2014     1     1         2         1      AA    JFK    LAX      350
        ---                                                                     
    253312:  2014    10    31         1       -30      UA    LGA    IAH      201
    253313:  2014    10    31        -5       -14      UA    EWR    IAH      189
    253314:  2014    10    31        -8        16      MQ    LGA    RDU       83
    253315:  2014    10    31        -4        15      MQ    LGA    DTW       75
    253316:  2014    10    31        -5         1      MQ    LGA    SDF      110
            distance  hour    speed delay
               <int> <int>    <num> <int>
         1:     2475     9 413.6490    27
         2:     2475    11 409.0909    10
         3:     2475    19 423.0769    11
         4:     1035     7 395.5414   -34
         5:     2475    13 424.2857     3
        ---                              
    253312:     1416    14 422.6866   -29
    253313:     1400     8 444.4444   -19
    253314:      431    11 311.5663     8
    253315:      502    11 401.6000    11
    253316:      659     8 359.4545    -4

``` r
flights[, sort(unique(hour))]
```

     [1]  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23

## Delete columns

``` r
flights[, c("delay") := NULL]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour    speed
          <int> <int>    <num>
    1:     2475     9 413.6490
    2:     2475    11 409.0909
    3:     2475    19 423.0769
    4:     1035     7 395.5414
    5:     2475    13 424.2857
    6:     2454    18 434.3363

Alternatively

``` r
flights[, `:=`(delay = NULL)]
# or, if only one column
flights[, delay := NULL]
```

## Grouping

``` r
flights[, max_speed := max(speed), by = .(origin, dest)]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour    speed max_speed
          <int> <int>    <num>     <num>
    1:     2475     9 413.6490  526.5957
    2:     2475    11 409.0909  526.5957
    3:     2475    19 423.0769  526.5957
    4:     1035     7 395.5414  517.5000
    5:     2475    13 424.2857  526.5957
    6:     2454    18 434.3363  518.4507

## Multiple columns

``` r
in_cols <- c("dep_delay", "arr_delay")
out_cols <- c("max_dep_delay", "max_arr_delay")
flights[, c(out_cols) := lapply(.SD, max),
        by = month, .SDcols = in_cols]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour    speed max_speed max_dep_delay max_arr_delay
          <int> <int>    <num>     <num>         <int>         <int>
    1:     2475     9 413.6490  526.5957           973           996
    2:     2475    11 409.0909  526.5957           973           996
    3:     2475    19 423.0769  526.5957           973           996
    4:     1035     7 395.5414  517.5000           973           996
    5:     2475    13 424.2857  526.5957           973           996
    6:     2454    18 434.3363  518.4507           973           996

Clean up

``` r
flights[, c("speed", "max_speed", "max_dep_delay", 
            "max_arr_delay") := NULL]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     1035     7
    5:     2475    13
    6:     2454    18

Convert multiple columns from character to factor

``` r
flights[, names(.SD) := lapply(.SD, as.factor), .SDcols = is.character]
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <fctr> <fctr> <fctr>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     1035     7
    5:     2475    13
    6:     2454    18

``` r
factor_cols <- sapply(flights, is.factor)
flights[, names(.SD) := lapply(.SD, as.character),
        .SDcols = factor_cols]
str(flights[, ..factor_cols])
```

    Classes 'data.table' and 'data.frame':  253316 obs. of  3 variables:
     $ carrier: chr  "AA" "AA" "AA" "AA" ...
     $ origin : chr  "JFK" "JFK" "JFK" "LGA" ...
     $ dest   : chr  "LAX" "LAX" "LAX" "PBI" ...
     - attr(*, ".internal.selfref")=<externalptr> 

# `:=` and `copy()`

## Side effects

Return the maximum speed for each month and add a speed column to
flights

``` r
foo <- function(DT) {
  DT[, speed := distance / (air_time / 60)]
  DT[, .(max_speed = max(speed)), by = month]
}
foo(flights)
```

        month max_speed
        <int>     <num>
     1:     1  535.6425
     2:     2  535.6425
     3:     3  549.0756
     4:     4  585.6000
     5:     5  544.2857
     6:     6  608.5714
     7:     7  630.4348
     8:     8  532.5939
     9:     9  595.2995
    10:    10  546.9231

``` r
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour    speed
          <int> <int>    <num>
    1:     2475     9 413.6490
    2:     2475    11 409.0909
    3:     2475    19 423.0769
    4:     1035     7 395.5414
    5:     2475    13 424.2857
    6:     2454    18 434.3363

## Deep copies

To leave the original unchanged, use `copy()`.

``` r
flights[, speed := NULL]
foo <- function(DT) {
  DT <- copy(DT)
  DT[, speed := distance / (air_time / 60)]
  DT[, .(max_speed = max(speed)), by = month]
}
foo(flights)
```

        month max_speed
        <int>     <num>
     1:     1  535.6425
     2:     2  535.6425
     3:     3  549.0756
     4:     4  585.6000
     5:     5  544.2857
     6:     6  608.5714
     7:     7  630.4348
     8:     8  532.5939
     9:     9  595.2995
    10:    10  546.9231

``` r
head(flights)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1        -8       -26      AA    LGA    PBI      157
    5:  2014     1     1         2         1      AA    JFK    LAX      350
    6:  2014     1     1         4         0      AA    EWR    LAX      339
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     1035     7
    5:     2475    13
    6:     2454    18

When we store the column names on to a variable, e.g., DT_n = names(DT),
and then add/update/delete column(s) by reference. It would also modify
DT_n, unless we do copy(names(DT)).

``` r
DT <- data.table(x = 1L, y = 2L)
DT_n <- names(DT)
DT_n
```

    [1] "x" "y"

``` r
DT[, z := 3L]
DT_n
```

    [1] "x" "y" "z"

``` r
DT_n <- copy(names(DT))
DT[, w := 4L]
DT_n
```

    [1] "x" "y" "z"
