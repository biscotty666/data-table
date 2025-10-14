# Keys and fast binary search based subset


``` r
library(data.table)
flights <- fread("data/flights14.csv")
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

# Keys in i

## What is a key

A faster alternative to subsetting with logical expressions or row
numbers or `order()`.

``` r
set.seed(1L)
DF <- data.frame(
  ID1 = sample(letters[1:2], 10, TRUE),
  ID2 = sample(1:3, 10, TRUE),
  val = sample(10),
  stringsAsFactors = F,
  row.names = sample(LETTERS[1:10])
)
DF
```

      ID1 ID2 val
    I   a   1  10
    D   a   3   9
    G   a   1   4
    A   a   1   7
    B   a   1   1
    E   b   1   8
    C   b   2   3
    J   b   1   2
    F   b   1   5
    H   a   2   6

``` r
rownames(DF)
```

     [1] "I" "D" "G" "A" "B" "E" "C" "J" "F" "H"

Subset by name

``` r
DF["C", ]
```

      ID1 ID2 val
    C   b   2   3

Probelem: each row is limited to exactly one row name, and they must be
unique.

``` r
DT <- as.data.table(DF)
DT
```

           ID1   ID2   val
        <char> <int> <int>
     1:      a     1    10
     2:      a     3     9
     3:      a     1     4
     4:      a     1     7
     5:      a     1     1
     6:      b     1     8
     7:      b     2     3
     8:      b     1     2
     9:      b     1     5
    10:      a     2     6

To preserve the rownames

``` r
as.data.table(DF, keep.rownames = T)
```

            rn    ID1   ID2   val
        <char> <char> <int> <int>
     1:      I      a     1    10
     2:      D      a     3     9
     3:      G      a     1     4
     4:      A      a     1     7
     5:      B      a     1     1
     6:      E      b     1     8
     7:      C      b     2     3
     8:      J      b     1     2
     9:      F      b     1     5
    10:      H      a     2     6

Setting a key does two things:

1.  physically reorders the rows of the data.table by the column(s)
    provided by reference, always in increasing order.
2.  marks those columns as key columns by setting an attribute called
    sorted to the data.table.

Since the rows are reordered, a data.table can have at most one key
because it can not be sorted in more than one way.

## Set, get and use keys

Set the origin column as the key

``` r
setkey(flights, origin)
head(flights)
```

    Key: <origin>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1         4         0      AA    EWR    LAX      339
    2:  2014     1     1        -5       -17      AA    EWR    MIA      161
    3:  2014     1     1       191       185      AA    EWR    DFW      214
    4:  2014     1     1        -1        -2      AA    EWR    DFW      214
    5:  2014     1     1        -3       -10      AA    EWR    MIA      154
    6:  2014     1     1         4       -17      AA    EWR    DFW      215
       distance  hour
          <int> <int>
    1:     2454    18
    2:     1085    16
    3:     1372    16
    4:     1372    14
    5:     1085     6
    6:     1372     9

Use key column to subset rows origin “JFK”

3 alternatives

``` r
flights[.("JFK")] |> head()
```

    Key: <origin>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1         2         1      AA    JFK    LAX      350
    5:  2014     1     1        -2       -18      AA    JFK    LAX      338
    6:  2014     1     1        -3       -14      AA    JFK    LAX      356
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     2475    13
    5:     2475    21
    6:     2475    15

``` r
flights[J("JFK")] |> head()
```

    Key: <origin>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1         2         1      AA    JFK    LAX      350
    5:  2014     1     1        -2       -18      AA    JFK    LAX      338
    6:  2014     1     1        -3       -14      AA    JFK    LAX      356
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     2475    13
    5:     2475    21
    6:     2475    15

``` r
flights[list("JFK")] |> head()
```

    Key: <origin>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1         2         1      AA    JFK    LAX      350
    5:  2014     1     1        -2       -18      AA    JFK    LAX      338
    6:  2014     1     1        -3       -14      AA    JFK    LAX      356
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     2475    13
    5:     2475    21
    6:     2475    15

Get the key:

``` r
key(flights)
```

    [1] "origin"

## Keys and multiple columns

Key on both origin and dest

``` r
setkey(flights, origin, dest)
head(flights)
```

    Key: <origin, dest>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     2        -2       -25      EV    EWR    ALB       30
    2:  2014     1     3        88        79      EV    EWR    ALB       29
    3:  2014     1     4       220       211      EV    EWR    ALB       32
    4:  2014     1     4        35        19      EV    EWR    ALB       32
    5:  2014     1     5        47        42      EV    EWR    ALB       26
    6:  2014     1     5        66        62      EV    EWR    ALB       31
       distance  hour
          <int> <int>
    1:      143     7
    2:      143    23
    3:      143    15
    4:      143     7
    5:      143     8
    6:      143    23

``` r
key(flights)
```

    [1] "origin" "dest"  

Subset flights from JFK to MIA

``` r
flights[.("JFK", "MIA")] |> head()
```

    Key: <origin, dest>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        -1       -17      AA    JFK    MIA      161
    2:  2014     1     1         7        -8      AA    JFK    MIA      166
    3:  2014     1     1         2        -1      AA    JFK    MIA      164
    4:  2014     1     1         6         3      AA    JFK    MIA      157
    5:  2014     1     1         6       -12      AA    JFK    MIA      154
    6:  2014     1     1        16        -7      DL    JFK    MIA      156
       distance  hour
          <int> <int>
    1:     1089    15
    2:     1089     9
    3:     1089    12
    4:     1089     5
    5:     1089    17
    6:     1089    16

To subset by origin, just leave out dest. To subset by dest

``` r
flights[.(unique(origin), "MIA")]
```

    Key: <origin, dest>
           year month   day dep_delay arr_delay carrier origin   dest air_time
          <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
       1:  2014     1     1        -5       -17      AA    EWR    MIA      161
       2:  2014     1     1        -3       -10      AA    EWR    MIA      154
       3:  2014     1     1        -5        -8      AA    EWR    MIA      157
       4:  2014     1     1        43        42      UA    EWR    MIA      155
       5:  2014     1     1        60        49      UA    EWR    MIA      162
      ---                                                                     
    9924:  2014    10    31       -11        -8      AA    LGA    MIA      157
    9925:  2014    10    31        -5       -11      AA    LGA    MIA      150
    9926:  2014    10    31        -2        10      AA    LGA    MIA      156
    9927:  2014    10    31        -2       -16      AA    LGA    MIA      156
    9928:  2014    10    31         1       -11      US    LGA    MIA      164
          distance  hour
             <int> <int>
       1:     1085    16
       2:     1085     6
       3:     1085    11
       4:     1085    15
       5:     1085    21
      ---               
    9924:     1096    13
    9925:     1096     9
    9926:     1096     6
    9927:     1096    19
    9928:     1096    15

# Combining keys with j and by

## Select in j

Get the arr_delay for LGA-TPA flights

``` r
flights[.("LGA", "TPA"), .(arr_delay)]
```

          arr_delay
              <int>
       1:         1
       2:        14
       3:       -17
       4:        -4
       5:       -12
      ---          
    1848:        39
    1849:       -24
    1850:       -12
    1851:        21
    1852:       -11

## Chaining

Sort the above.

``` r
flights[.("LGA", "TPA"), .(arr_delay)][order(-arr_delay)]
```

          arr_delay
              <int>
       1:       486
       2:       380
       3:       351
       4:       318
       5:       300
      ---          
    1848:       -40
    1849:       -43
    1850:       -46
    1851:       -48
    1852:       -49

## Compute in j

``` r
flights[.("LGA", "TPA"), max(arr_delay)]
```

    [1] 486

## Sub-assign by reference in j

``` r
flights[, sort(unique(hour))]
```

     [1]  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24

Replace 24 with 0 using keys

``` r
setkey(flights, hour)
key(flights)
```

    [1] "hour"

``` r
flights[.(24), hour := 0L]
key(flights)
```

    NULL

Since values in the key column were changed, it is no longer sorted by
hour.

``` r
flights[, sort(unique(hour))]
```

     [1]  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23

## Aggregation using `by`

Reset key

``` r
setkey(flights, origin, dest)
```

Get maximum departure delay by month for flights from JFK, ordered by
month.

``` r
ans <- flights["JFK", max(dep_delay), keyby = month]
head(ans)
```

    Key: <month>
       month    V1
       <int> <int>
    1:     1   881
    2:     2  1014
    3:     3   920
    4:     4  1241
    5:     5   853
    6:     6   798

``` r
key(ans)
```

    [1] "month"

``` r
key(flights)
```

    [1] "origin" "dest"  

# `mult` and `nomatch`

## `mult`

Returns all, first or last rows of result.

``` r
flights[.("JFK", "MIA"), mult = "first"]
```

    Key: <origin, dest>
        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1         6         3      AA    JFK    MIA      157
       distance  hour
          <int> <int>
    1:     1089     5

Subset only the last matching row of all the rows where origin matches
“LGA”, “JFK”, “EWR” and dest matches “XNA”

``` r
flights[.(c("LGA", "JKF", "EWR"), "XNA"), mult = "last"]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     5    23       163       148      MQ    LGA    XNA      158
    2:    NA    NA    NA        NA        NA    <NA>    JKF    XNA       NA
    3:  2014     2     3       231       268      EV    EWR    XNA      184
       distance  hour
          <int> <int>
    1:     1147    18
    2:       NA    NA
    3:     1131    12

The query “JFK”, “XNA” doesn’t match any rows in flights and therefore
returns NA.

## `nomatch`

Only subset rows if there is a match

``` r
flights[.(c("LGA", "JKF", "EWR"), "XNA"), mult = "last", nomatch = NULL]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     5    23       163       148      MQ    LGA    XNA      158
    2:  2014     2     3       231       268      EV    EWR    XNA      184
       distance  hour
          <int> <int>
    1:     1147    18
    2:     1131    12

# Binary search vs vector scans

Remove key so that vector scan will be used.

``` r
setkey(flights, NULL)
```

## Performance of binary search

Create a sample table with 20 million rows

``` r
set.seed(2L)
N <- 2e7L
DT <- data.table(
  x = sample(letters, N, TRUE),
  y = sample(1000L, N, TRUE),
  val = runif(N)
)
print(object.size(DT), units = "Mb")
```

    381.5 Mb

``` r
key(DT)
```

    NULL

Vector subsetting

``` r
t1 <- system.time(ans1 <- DT[x == "g" & y == 877L])
t1
```

       user  system elapsed 
      0.459   0.108   0.183 

``` r
head(ans1)
```

            x     y        val
       <char> <int>      <num>
    1:      g   877 0.57059767
    2:      g   877 0.74859806
    3:      g   877 0.03616756
    4:      g   877 0.28087868
    5:      g   877 0.83727299
    6:      g   877 0.43867189

``` r
dim(ans1)
```

    [1] 762   3

With keys

``` r
setkeyv(DT, c("x", "y"))
key(DT)
```

    [1] "x" "y"

``` r
t2 <- system.time(ans2 <- DT[.("g", 877L)])
t2
```

       user  system elapsed 
      0.001   0.000   0.001 

``` r
head(ans2)
```

    Key: <x, y>
            x     y        val
       <char> <int>      <num>
    1:      g   877 0.57059767
    2:      g   877 0.74859806
    3:      g   877 0.03616756
    4:      g   877 0.28087868
    5:      g   877 0.83727299
    6:      g   877 0.43867189

``` r
dim(ans2)
```

    [1] 762   3

With keys and the ordering, binary search can be used.
