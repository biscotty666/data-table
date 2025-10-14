# data.table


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

``` r
dim(flights)
```

    [1] 253316     11

``` r
class(flights)
```

    [1] "data.table" "data.frame"

# Basics

``` r
DT <- data.table(
  ID = c("b","b","b","a","a","c"),
  a = 1:6,
  b = 7:12,
  c = 13:18
)
DT
```

           ID     a     b     c
       <char> <int> <int> <int>
    1:      b     1     7    13
    2:      b     2     8    14
    3:      b     3     9    15
    4:      a     4    10    16
    5:      a     5    11    17
    6:      c     6    12    18

## Subset rows

Get all the flights with “JFK” as the origin airport in the month of
June

``` r
ans <- flights[origin == "JFK" & month == 6L]
head(ans)
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     6     1        -9        -5      AA    JFK    LAX      324
    2:  2014     6     1       -10       -13      AA    JFK    LAX      329
    3:  2014     6     1        18        -1      AA    JFK    LAX      326
    4:  2014     6     1        -6       -16      AA    JFK    LAX      320
    5:  2014     6     1        -4       -45      AA    JFK    LAX      326
    6:  2014     6     1        -6       -23      AA    JFK    LAX      329
       distance  hour
          <int> <int>
    1:     2475     8
    2:     2475    12
    3:     2475     7
    4:     2475    10
    5:     2475    18
    6:     2475    14

Get the first two rows

``` r
flights[1:2]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11

Sort flights by origin in ascending and dest in descending

``` r
flights[order(origin, -dest)] %>% head()
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     5         6        49      EV    EWR    XNA      195
    2:  2014     1     6         7        13      EV    EWR    XNA      190
    3:  2014     1     7        -6       -13      EV    EWR    XNA      179
    4:  2014     1     8        -7       -12      EV    EWR    XNA      184
    5:  2014     1     9        16         7      EV    EWR    XNA      181
    6:  2014     1    13        66        66      EV    EWR    XNA      188
       distance  hour
          <int> <int>
    1:     1131     8
    2:     1131     8
    3:     1131     8
    4:     1131     8
    5:     1131     8
    6:     1131     9

## Select columns

Return as vector

``` r
flights[, arr_delay] %>% head()
```

    [1]  13  13   9 -26   1   0

Return as data.table

``` r
flights[, list(arr_delay)] %>% head()
```

       arr_delay
           <int>
    1:        13
    2:        13
    3:         9
    4:       -26
    5:         1
    6:         0

Shorthand

``` r
flights[, .(arr_delay)] %>% head()
```

       arr_delay
           <int>
    1:        13
    2:        13
    3:         9
    4:       -26
    5:         1
    6:         0

Select multiple columns

``` r
flights[, .(arr_delay, dep_delay)] %>% head()
```

       arr_delay dep_delay
           <int>     <int>
    1:        13        14
    2:        13        -3
    3:         9         2
    4:       -26        -8
    5:         1         2
    6:         0         4

Change names

``` r
flights[, .("arrival delay" = arr_delay, "departure delay" = dep_delay)] %>% head()
```

       arrival delay departure delay
               <int>           <int>
    1:            13              14
    2:            13              -3
    3:             9               2
    4:           -26              -8
    5:             1               2
    6:             0               4

## Computations in j

How many trips have a delay \< 0

``` r
flights[, sum((arr_delay + dep_delay) < 0)]
```

    [1] 141814

## Subset i and do in j

Calculate the average arrival and departure delay for all flights with
“JFK” as the origin airport in the month of June.

``` r
flights[origin == "JFK" & month == 6L,
        .(m_arr = mean(arr_delay), m_dep = mean(dep_delay))]
```

          m_arr    m_dep
          <num>    <num>
    1: 5.839349 9.807884

How many trips in the month of June from JFK?

note that the selection of `dest` is arbitrary, and any other variable
would work. A different approach with `.N` is shown later.

``` r
flights[origin == "JFK" & month == 6L, length(dest)]
```

    [1] 8422

``` r
flights[origin == "JFK" & month == 6L, .N]
```

    [1] 8422

## Column selection with names

``` r
flights[, c("arr_delay", "dep_delay")]
```

            arr_delay dep_delay
                <int>     <int>
         1:        13        14
         2:        13        -3
         3:         9         2
         4:       -26        -8
         5:         1         2
        ---                    
    253312:       -30         1
    253313:       -14        -5
    253314:        16        -8
    253315:        15        -4
    253316:         1        -5

If the column names are assigned to a variable

``` r
select_cols <- c("arr_delay", "dep_delay")
flights[, ..select_cols]
```

            arr_delay dep_delay
                <int>     <int>
         1:        13        14
         2:        13        -3
         3:         9         2
         4:       -26        -8
         5:         1         2
        ---                    
    253312:       -30         1
    253313:       -14        -5
    253314:        16        -8
    253315:        15        -4
    253316:         1        -5

Alternatively

``` r
flights[, select_cols, with = F]
```

            arr_delay dep_delay
                <int>     <int>
         1:        13        14
         2:        13        -3
         3:         9         2
         4:       -26        -8
         5:         1         2
        ---                    
    253312:       -30         1
    253313:       -14        -5
    253314:        16        -8
    253315:        15        -4
    253316:         1        -5

# Aggregations

## Grouping using `by`

What is the number of trips per origin airport

``` r
flights[, .(.N), by = .(origin)]
```

       origin     N
       <char> <int>
    1:    JFK 81483
    2:    LGA 84433
    3:    EWR 87400

Or

``` r
flights[, .(.N), by = "origin"]
```

       origin     N
       <char> <int>
    1:    JFK 81483
    2:    LGA 84433
    3:    EWR 87400

Or, since there is only 1 column and one grouping

``` r
flights[, .N, by =origin]
```

       origin     N
       <char> <int>
    1:    JFK 81483
    2:    LGA 84433
    3:    EWR 87400

what is the total number for each origin/destination pair for AA.

``` r
flights[carrier == "AA", .N, by = .(origin, dest)]
```

        origin   dest     N
        <char> <char> <int>
     1:    JFK    LAX  3387
     2:    LGA    PBI   245
     3:    EWR    LAX    62
     4:    JFK    MIA  1876
     5:    JFK    SEA   298
     6:    EWR    MIA   848
     7:    JFK    SFO  1312
     8:    JFK    BOS  1173
     9:    JFK    ORD   432
    10:    JFK    IAH     7
    11:    JFK    AUS   297
    12:    EWR    DFW  1618
    13:    LGA    ORD  4366
    14:    JFK    STT   229
    15:    JFK    SJU   690
    16:    LGA    MIA  3334
    17:    LGA    DFW  3785
    18:    JFK    LAS   595
    19:    JFK    MCO   597
    20:    JFK    EGE    85
    21:    JFK    DFW   474
    22:    JFK    SAN   299
    23:    JFK    DCA   172
    24:    EWR    PHX   121
        origin   dest     N

What is the average arrival and departure delay by month for these
flights

``` r
flights[carrier == "AA",
        .(mean(arr_delay), mean(dep_delay)),
        by = .(origin, dest, month)]
```

         origin   dest month         V1         V2
         <char> <char> <int>      <num>      <num>
      1:    JFK    LAX     1   6.590361 14.2289157
      2:    LGA    PBI     1  -7.758621  0.3103448
      3:    EWR    LAX     1   1.366667  7.5000000
      4:    JFK    MIA     1  15.720670 18.7430168
      5:    JFK    SEA     1  14.357143 30.7500000
     ---                                          
    196:    LGA    MIA    10  -6.251799 -1.4208633
    197:    JFK    MIA    10  -1.880184  6.6774194
    198:    EWR    PHX    10  -3.032258 -4.2903226
    199:    JFK    MCO    10 -10.048387 -1.6129032
    200:    JFK    DCA    10  16.483871 15.5161290

## Sorting

``` r
flights[carrier == "AA",
        .(mean(arr_delay), mean(dep_delay)),
        keyby = .(origin, dest, month)]
```

    Key: <origin, dest, month>
         origin   dest month         V1         V2
         <char> <char> <int>      <num>      <num>
      1:    EWR    DFW     1   6.427673 10.0125786
      2:    EWR    DFW     2  10.536765 11.3455882
      3:    EWR    DFW     3  12.865031  8.0797546
      4:    EWR    DFW     4  17.792683 12.9207317
      5:    EWR    DFW     5  18.487805 18.6829268
     ---                                          
    196:    LGA    PBI     1  -7.758621  0.3103448
    197:    LGA    PBI     2  -7.865385  2.4038462
    198:    LGA    PBI     3  -5.754098  3.0327869
    199:    LGA    PBI     4 -13.966667 -4.7333333
    200:    LGA    PBI     5 -10.357143 -6.8571429

## Chaining

Output origin in ascending order and destination in descending order.

``` r
flights[carrier == "AA", .N, by = .(origin, dest)
        ][order(origin, -dest)]
```

        origin   dest     N
        <char> <char> <int>
     1:    EWR    PHX   121
     2:    EWR    MIA   848
     3:    EWR    LAX    62
     4:    EWR    DFW  1618
     5:    JFK    STT   229
     6:    JFK    SJU   690
     7:    JFK    SFO  1312
     8:    JFK    SEA   298
     9:    JFK    SAN   299
    10:    JFK    ORD   432
    11:    JFK    MIA  1876
    12:    JFK    MCO   597
    13:    JFK    LAX  3387
    14:    JFK    LAS   595
    15:    JFK    IAH     7
    16:    JFK    EGE    85
    17:    JFK    DFW   474
    18:    JFK    DCA   172
    19:    JFK    BOS  1173
    20:    JFK    AUS   297
    21:    LGA    PBI   245
    22:    LGA    ORD  4366
    23:    LGA    MIA  3334
    24:    LGA    DFW  3785
        origin   dest     N

## Expressiong in `by`

How many flight started late but arrived early.

``` r
flights[, .N, .(dep_delay > 0, arr_delay>0)]
```

       dep_delay arr_delay      N
          <lgcl>    <lgcl>  <int>
    1:      TRUE      TRUE  72836
    2:     FALSE      TRUE  34583
    3:     FALSE     FALSE 119304
    4:      TRUE     FALSE  26593

26593 flights left late but did not arrive late.

## Multiple columns in `j`

``` r
DT
```

           ID     a     b     c
       <char> <int> <int> <int>
    1:      b     1     7    13
    2:      b     2     8    14
    3:      b     3     9    15
    4:      a     4    10    16
    5:      a     5    11    17
    6:      c     6    12    18

``` r
DT[, print(.SD), by = ID]
```

           a     b     c
       <int> <int> <int>
    1:     1     7    13
    2:     2     8    14
    3:     3     9    15
           a     b     c
       <int> <int> <int>
    1:     4    10    16
    2:     5    11    17
           a     b     c
       <int> <int> <int>
    1:     6    12    18

    Empty data.table (0 rows and 1 cols): ID

## compute on multiple columns

``` r
DT[, lapply(.SD, mean), by = ID]
```

           ID     a     b     c
       <char> <num> <num> <num>
    1:      b   2.0   8.0  14.0
    2:      a   4.5  10.5  16.5
    3:      c   6.0  12.0  18.0

``` r
flights[carrier == "AA",
        lapply(.SD, mean),
        by = .(origin, dest, month),
        .SDcols = c("arr_delay", "dep_delay")]
```

         origin   dest month  arr_delay  dep_delay
         <char> <char> <int>      <num>      <num>
      1:    JFK    LAX     1   6.590361 14.2289157
      2:    LGA    PBI     1  -7.758621  0.3103448
      3:    EWR    LAX     1   1.366667  7.5000000
      4:    JFK    MIA     1  15.720670 18.7430168
      5:    JFK    SEA     1  14.357143 30.7500000
     ---                                          
    196:    LGA    MIA    10  -6.251799 -1.4208633
    197:    JFK    MIA    10  -1.880184  6.6774194
    198:    EWR    PHX    10  -3.032258 -4.2903226
    199:    JFK    MCO    10 -10.048387 -1.6129032
    200:    JFK    DCA    10  16.483871 15.5161290

## Subset `SD` for each group

Return the first two rows of each month

``` r
flights[, head(.SD, 2), by = month] %>% head()
```

       month  year   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:     1  2014     1        14        13      AA    JFK    LAX      359
    2:     1  2014     1        -3        13      AA    JFK    LAX      363
    3:     2  2014     1        -1         1      AA    JFK    LAX      358
    4:     2  2014     1        -5         3      AA    JFK    LAX      358
    5:     3  2014     1       -11        36      AA    JFK    LAX      375
    6:     3  2014     1        -3        14      AA    JFK    LAX      368
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475     8
    4:     2475    11
    5:     2475     8
    6:     2475    11

Concatenate column a and b

``` r
DT[, .(val = c(a,b)), by = ID]
```

            ID   val
        <char> <int>
     1:      b     1
     2:      b     2
     3:      b     3
     4:      b     7
     5:      b     8
     6:      b     9
     7:      a     4
     8:      a     5
     9:      a    10
    10:      a    11
    11:      c     6
    12:      c    12

Concatenate, but return a list

``` r
DT[, .(val = list(c(a,b))), by = ID]
```

           ID         val
       <char>      <list>
    1:      b 1,2,3,7,8,9
    2:      a  4, 5,10,11
    3:      c        6,12

# Store statistical models

Do long distance flights cover up departure delay more than short
distance flights? Does it vary by month

``` r
flights[, `:=`(makeup = dep_delay - arr_delay)]
```

``` r
makeup_models <- flights[,
                         .(fit = list(lm(makeup ~ distance))),
                         by = .(month)]
makeup_models[, .(coefdist = coef(fit[[1]])[2],
                  rsq = summary(fit[[1]])$r.squared),
              by = .(month)]
```

        month      coefdist          rsq
        <int>         <num>        <num>
     1:     1  0.0042864543 2.664617e-02
     2:     2 -0.0036042523 2.211601e-02
     3:     3  0.0012742633 3.661327e-03
     4:     4  0.0018003305 5.912241e-03
     5:     5  0.0021486474 7.794517e-03
     6:     6 -0.0000427658 3.261486e-06
     7:     7  0.0028011128 1.199733e-02
     8:     8  0.0029923379 1.910536e-02
     9:     9  0.0014305778 4.917775e-03
    10:    10  0.0022125344 1.099980e-02
