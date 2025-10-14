# Secondary indices and auto indexing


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

# Secondary indices

Secondary indices are similar to keys in data.table, except for two
major differences:

- It doesn’t physically reorder the entire data.table in RAM. Instead,
  it only computes the order for the set of columns provided and stores
  that order vector in an additional attribute called index.
- There can be more than one secondary index for a data.table (as we
  will see below)

## Setting and getting secondary indices

Set the origin column as a secondary index

``` r
setindex(flights, origin)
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

``` r
names(attributes(flights))
```

    [1] "names"             "row.names"         "class"            
    [4] ".internal.selfref" "index"            

Note flights is not reordered, and an index has been added.
`setindex(flights, NULL)` would remove all secondary indices.

Get the secondary indices

``` r
indices(flights)
```

    [1] "origin"

``` r
setindex(flights, origin, dest)
indices(flights)
```

    [1] "origin"       "origin__dest"

## Using secondary indices

When the data set is large, the re-ordering of the table can be
expensive, outweighing the speed gain of the search. Unless the
reordered set will be used multiple times, it may be faster to use
secondary indices. Additionally:

- there can be multiple indices, unlike keys
- secondary indices can be reused
- the `on` argument allows for automatic creation and reuse of secondary
  indices

# Fast subsetting with `on` argument

`on` argument

- enables subsetting by computing secondary indices on the fly. This
  eliminates having to do setindex() every time.
- allows easy reuse of existing indices by just checking the attributes.
- allows for a cleaner syntax by having the columns on which the subset
  is performed as part of the syntax. This makes the code easier to
  follow when looking at it at a later point.

Note that on argument can also be used on keyed subsets as well. In
fact, we encourage providing the on argument even when subsetting using
keys for better readability.

## Fast subsets in i

Get all flights from JFK

``` r
flights["JFK", on = "origin"]
```

            year month   day dep_delay arr_delay carrier origin   dest air_time
           <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
        1:  2014     1     1        14        13      AA    JFK    LAX      359
        2:  2014     1     1        -3        13      AA    JFK    LAX      363
        3:  2014     1     1         2         9      AA    JFK    LAX      351
        4:  2014     1     1         2         1      AA    JFK    LAX      350
        5:  2014     1     1        -2       -18      AA    JFK    LAX      338
       ---                                                                     
    81479:  2014    10    31        -4       -21      UA    JFK    SFO      337
    81480:  2014    10    31        -2       -37      UA    JFK    SFO      344
    81481:  2014    10    31         0       -33      UA    JFK    LAX      320
    81482:  2014    10    31        -6       -38      UA    JFK    SFO      343
    81483:  2014    10    31        -6       -38      UA    JFK    LAX      323
           distance  hour
              <int> <int>
        1:     2475     9
        2:     2475    11
        3:     2475    19
        4:     2475    13
        5:     2475    21
       ---               
    81479:     2586    17
    81480:     2586    18
    81481:     2475    17
    81482:     2586     9
    81483:     2475    11

If the index already exists, it would be used, otherwise it is
automatically calculated, but not saved.

``` r
setindex(flights, origin)
flights["JFK", on = "origin", verbose = T][1:5]
```

    i.V1 has same type (character) as x.origin. No coercion needed.
    on= matches existing index, using index
    Starting bmerge ...
    forder.c received 1 rows and 1 columns
    forderReuseSorting: opt=-1, took 0.000s
    bmerge: looping bmerge_r took 0.000s
    bmerge: took 0.000s
    bmerge done in 0.000s elapsed (0.000s cpu)
    Constructing irows for '!byjoin || nqbyjoin' ... 0.000s elapsed (0.003s cpu) 

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1         2         1      AA    JFK    LAX      350
    5:  2014     1     1        -2       -18      AA    JFK    LAX      338
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     2475    13
    5:     2475    21

Subset on origin and destination

``` r
flights[.("JFK", "LAX"), on = c("origin", "dest")][1:5]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1        14        13      AA    JFK    LAX      359
    2:  2014     1     1        -3        13      AA    JFK    LAX      363
    3:  2014     1     1         2         9      AA    JFK    LAX      351
    4:  2014     1     1         2         1      AA    JFK    LAX      350
    5:  2014     1     1        -2       -18      AA    JFK    LAX      338
       distance  hour
          <int> <int>
    1:     2475     9
    2:     2475    11
    3:     2475    19
    4:     2475    13
    5:     2475    21

## Select in j

Return arr_delay column alone as a data.table corresponding to origin =
“LGA” and dest = “TPA”

``` r
flights[.("LGA", "TPA"), .(arr_delay), on = c("origin", "dest")]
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

Reorder the above.

``` r
flights[.("LGA", "TPA"), .(arr_delay), on = c("origin", "dest")
        ][order(-arr_delay)]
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
flights[.("LGA", "TPA"), max(arr_delay), on = c("origin", "dest")]
```

    [1] 486

## subassign by reference with `:=` in j

``` r
flights[.(24L), hour := 0L, on = "hour"]
flights[, sort(unique(hour))]
```

     [1]  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23

## Aggregation with by

Get the maximum departure delay for each month corresponding to origin =
“JFK”. Order the result by month

``` r
flights["JFK", max(dep_delay), keyby = month, on = "origin"]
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
     7:     7   926
     8:     8   772
     9:     9   553
    10:    10   848

## `mult` argument

Subset only the first matching row where dest matches “BOS” and “DAY”

``` r
flights[c("BOS", "DAY"), on = "dest", mult = "first"]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014     1     1         3         1      AA    JFK    BOS       39
    2:  2014     1     1        25        35      EV    EWR    DAY      102
       distance  hour
          <int> <int>
    1:      187    12
    2:      533    17

Subset only the last matching row where origin matches “LGA”, “JFK”,
“EWR” and dest matches “XNA”

``` r
flights[.(c("LGA", "JFK", "EWR"), "XNA"), 
        on = c("origin", "dest"), mult = "last"]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014    10    31        -5       -11      MQ    LGA    XNA      165
    2:    NA    NA    NA        NA        NA    <NA>    JFK    XNA       NA
    3:  2014    10    31        -2       -25      EV    EWR    XNA      160
       distance  hour
          <int> <int>
    1:     1147     6
    2:       NA    NA
    3:     1131     6

## `nomatch`

``` r
flights[.(c("LGA", "JFK", "EWR"), "XNA"), 
        on = c("origin", "dest"), mult = "last", nomatch = NULL]
```

        year month   day dep_delay arr_delay carrier origin   dest air_time
       <int> <int> <int>     <int>     <int>  <char> <char> <char>    <int>
    1:  2014    10    31        -5       -11      MQ    LGA    XNA      165
    2:  2014    10    31        -2       -25      EV    EWR    XNA      160
       distance  hour
          <int> <int>
    1:     1147     6
    2:     1131     6

# Auto indexing

With binary operators `==` and `%in%`, indices are automatically created
and saved as an attribute.

``` r
set.seed(1L)
dt <- data.table(x = sample(1e5L, 1e7L, TRUE),
                 y = runif(100L))
print(object.size(dt), units = "Mb")
```

    114.4 Mb

``` r
names(attributes(dt))
```

    [1] "names"             "row.names"         "class"            
    [4] ".internal.selfref"

``` r
(t1 <- system.time(ans <- dt[x == 989L]))
```

       user  system elapsed 
      0.491   0.050   0.150 

``` r
head(ans)
```

           x         y
       <int>     <num>
    1:   989 0.7757157
    2:   989 0.6813302
    3:   989 0.2815894
    4:   989 0.4954259
    5:   989 0.7885886
    6:   989 0.5547504

``` r
names(attributes(dt))
```

    [1] "names"             "row.names"         "class"            
    [4] ".internal.selfref" "index"            

``` r
indices(dt)
```

    [1] "x"

Successive subsets are very fast

``` r
(t2 <- system.time(dt[x == 989L]))
```

       user  system elapsed 
      0.009   0.011   0.021 

``` r
system.time(dt[x %in% 1989:2012])
```

       user  system elapsed 
      0.014   0.008   0.022 
