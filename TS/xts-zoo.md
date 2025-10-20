# Time Series - xts and zoo


``` r
library(data.table)
library(xts)
library(zoo)
library(pacman)
```

``` r
data("sample_matrix")
str(as.xts(sample_matrix))
```

    An xts object on 2007-01-02 / 2007-06-30 containing: 
      Data:    double [180, 4]
      Columns: Open, High, Low, Close
      Index:   POSIXct,POSIXt [180] (TZ: "")

``` r
dates <- seq(as.Date("2016-01-01"), length = 5, by = "days")
```

# xts vs matrix

``` r
data <- rnorm(5)
dates <- seq(as.Date("2016-01-01"), length = 5, by = "days")
smith <- xts(x = data, order.by = dates)
bday <- as.POSIXct("1899-05-08")
hayek <- xts(x = data, order.by = dates, born = bday)
smith
```

                     [,1]
    2016-01-01  2.0646250
    2016-01-02 -1.2394343
    2016-01-03  2.8350284
    2016-01-04  0.8473765
    2016-01-05  1.1307719

``` r
hayek
```

                     [,1]
    2016-01-01  2.0646250
    2016-01-02 -1.2394343
    2016-01-03  2.8350284
    2016-01-04  0.8473765
    2016-01-05  1.1307719

``` r
coredata(hayek)
```

               [,1]
    [1,]  2.0646250
    [2,] -1.2394343
    [3,]  2.8350284
    [4,]  0.8473765
    [5,]  1.1307719

Extract the index or the data

``` r
coredata(hayek)
```

               [,1]
    [1,]  2.0646250
    [2,] -1.2394343
    [3,]  2.8350284
    [4,]  0.8473765
    [5,]  1.1307719

``` r
class(coredata(hayek))
```

    [1] "matrix" "array" 

``` r
index(hayek)
```

    [1] "2016-01-01" "2016-01-02" "2016-01-03" "2016-01-04" "2016-01-05"

``` r
class(index(hayek))
```

    [1] "Date"

``` r
dim(hayek)
```

    [1] 5 1

Time-based indices are flexible as to class

``` r
dates <- as.Date("2016-01-01") + 0:4
ts_a <- xts(1:5, order.by = dates)
ts_b <- xts(1:5, order.by = as.POSIXct(dates))
ts_a[index(ts_b)]
```

               [,1]
    2016-01-01    1
    2016-01-02    2
    2016-01-03    3
    2016-01-04    4
    2016-01-05    5

``` r
ts_b[index(ts_a)]
```

               [,1]
    2016-01-01    1
    2016-01-02    2
    2016-01-03    3
    2016-01-04    4
    2016-01-05    5

# Importing, exporting, converting

## Converting

``` r
au <- as.xts(austres)
am <- as.matrix(au)
am2 <- as.matrix(austres)
class(au); class(am); class(am2); class(austres)
```

    [1] "xts" "zoo"

    [1] "matrix" "array" 

    [1] "matrix" "array" 

    [1] "ts"

``` r
head(am)
```

                 au
    1971 Q2 13067.3
    1971 Q3 13130.5
    1971 Q4 13198.4
    1972 Q1 13254.2
    1972 Q2 13303.7
    1972 Q3 13353.9

``` r
head(am2)
```

            [,1]
    [1,] 13067.3
    [2,] 13130.5
    [3,] 13198.4
    [4,] 13254.2
    [5,] 13303.7
    [6,] 13353.9

## Importing

``` r
dat <- read.csv("tmp_file.csv")
dat
```

              a b
    1/02/2015 1 3
    2/03/2015 2 4

``` r
xts(dat, order.by = as.Date(rownames(dat), "%m/%d/%Y"))
```

               a b
    2015-01-02 1 3
    2015-02-03 2 4

``` r
dat_zoo <- read.zoo("tmp_file.csv", index.column = 0,
                    sep = ",", format = "%m/%d/%Y")
dat_zoo
```

               a b
    2015-01-02 1 3
    2015-02-03 2 4

``` r
dat_xts <- as.xts(dat_zoo)
dat_xts
```

               a b
    2015-01-02 1 3
    2015-02-03 2 4

## Exporting

``` r
class(sunspots)
```

    [1] "ts"

``` r
sunspots_xts <- as.xts(sunspots)
class(sunspots_xts)
```

    [1] "xts" "zoo"

``` r
tmp <- tempfile()
write.zoo(sunspots_xts, sep = ",", file = tmp)
sun <- read.zoo(tmp, sep = ",", FUN = as.yearmon)
sun_xts <- as.xts(sun)
str(sun_xts)
```

    An xts object on Jan 1749 / Dec 1983 containing: 
      Data:    double [2820, 1]
      Index:   yearmon [2820] (TZ: "UTC")

# Time based queries

``` r
A["20090825"]       ## Aug 25, 2009
A["201203/201212"]  ## Mar to Dec 2012
A["/201601"]        ## Up to and including January 2016
```

``` r
x <- as.xts(x, order.by = index)
x_2016 <- x["2016"]
jan_march <- x["2016/2016-03-22"]
82 == length(jan_march)
```

    [1] TRUE

## Recurring intraday intervals

Using xts, you can slice days easily by using special notation in the i
= argument to the single bracket extraction (i.e. \[i, j\]).

All data between 8AM and 10AM

``` r
morn <- irreg["T08:00/T10:00"]
morn["2010-01-13"]
```

                        [,1]
    2010-01-13 08:07:00   41
    2010-01-13 09:28:00   42

## Row selection with time objects

``` r
x[dates]
```

                  [,1]
    2016-01-01  0.6105
    2016-01-02 -0.6426
    2016-01-03 -0.1386
    2016-01-04  0.2418
    2016-01-05  0.9751

``` r
x[as.POSIXct(dates)]
```

                  [,1]
    2016-01-01  0.6105
    2016-01-02 -0.6426
    2016-01-03 -0.1386
    2016-01-04  0.2418
    2016-01-05  0.9751

## Update and replace elements

``` r
dates <- as.Date(c("2016-01-01", "2016-01-02"))
x[dates]
```

                  [,1]
    2016-01-01  0.6105
    2016-01-02 -0.6426

``` r
x[dates] <- NA
x["2016-02-09/"] <- 0
x["2016-02-11"]
```

               [,1]
    2016-02-11    0

## first or last periods

``` r
temps <- read.zoo("source/Temps.csv", sep = ",", header = T)
lastweek <- last(temps, "1 week")
first(lastweek, "2 day")
```

               Temp.Max Temp.Mean Temp.Min
    2016-07-11       93        81       69
    2016-07-12       89        82       77

``` r
first(lastweek, "-2 day")
```

               Temp.Max Temp.Mean Temp.Min
    2016-07-13       86        78       68
    2016-07-14       89        80       68
    2016-07-15       75        72       60
    2016-07-16       79        69       60

Last 3 days of 1st week

``` r
last(first(temps, "1 week"), "3 days")
```

               Temp.Max Temp.Mean Temp.Min
    2016-07-01       74        69       60
    2016-07-02       78        66       56
    2016-07-03       79        68       59

Extract the first three days of the second week of temps

``` r
first(last(first(temps, "2 weeks"), "1 week"), "3 days")
```

               Temp.Max Temp.Mean Temp.Min
    2016-07-04       80        76       69
    2016-07-05       90        79       68
    2016-07-06       89        79       70

``` r
data <- read.csv("http://s3.amazonaws.com/assets.datacamp.com/production/course_1127/datasets/tmp_file.csv")
data
```

              a b
    1/02/2015 1 3
    2/03/2015 2 4

## Math operations

``` r
a <- xts(x = rep(1, 3), order.by = as.Date("2015-01-24") + 0:2)
names(a) <- "a"
b <- xts(x = 2, order.by = as.Date("2015-01-24"))
names(b) <- "b"
a;b
```

               a
    2015-01-24 1
    2015-01-25 1
    2015-01-26 1

               b
    2015-01-24 2

``` r
a + b
```

               a
    2015-01-24 3

``` r
a + as.numeric(b)
```

               a
    2015-01-24 3
    2015-01-25 3
    2015-01-26 3

### Non-overlapping indices

``` r
a + merge(b, index(a), fill = 0)
```

               a
    2015-01-24 3
    2015-01-25 1
    2015-01-26 1

``` r
a + merge(b, index(a), fill = na.locf)
```

               a
    2015-01-24 3
    2015-01-25 3
    2015-01-26 3

# Merging and modifying

``` r
index <- as.Date(c("2016-06-05", "2016-06-08",
                   "2016-06-09", "2016-06-13"))
x <- c(-1.2070657, 0.2774292, 1.0844412, -2.3456977)
a <- xts(x, order.by = index)
names(a) <- "a"
a
```

                        a
    2016-06-05 -1.2070657
    2016-06-08  0.2774292
    2016-06-09  1.0844412
    2016-06-13 -2.3456977

``` r
index <- as.Date(c("2016-06-05", "2016-06-06",
                   "2016-06-08", "2016-06-09"))
x <- c(0.4291247, 0.5060559, -0.5747400, -0.5466319)
b <- xts(x, order.by = index)
names(b) <- "b"
b
```

                        b
    2016-06-05  0.4291247
    2016-06-06  0.5060559
    2016-06-08 -0.5747400
    2016-06-09 -0.5466319

## By column with merge

``` r
merge(a, b, join = "inner")
```

                        a          b
    2016-06-05 -1.2070657  0.4291247
    2016-06-08  0.2774292 -0.5747400
    2016-06-09  1.0844412 -0.5466319

``` r
merge(a, b, join = "left", fill = 0)
```

                        a          b
    2016-06-05 -1.2070657  0.4291247
    2016-06-08  0.2774292 -0.5747400
    2016-06-09  1.0844412 -0.5466319
    2016-06-13 -2.3456977  0.0000000

## By row with rbind

``` r
temps <- as.xts(temps)
```

``` r
temps_june30 <- cbind(
  temp_max = as.xts(c(75), order.by = as.Date(c('2016-06-30'))),
  temp_mean = as.xts(c(73), order.by = as.Date(c('2016-06-30'))),
  temp_min = as.xts(c(63), order.by = as.Date(c('2016-06-30'))))
temps_july17 <- cbind(
  temp_max = as.xts(c(79), order.by = as.Date(c('2016-07-17'))),
  temp_mean = as.xts(c(70), order.by = as.Date(c('2016-07-17'))),
  temp_min = as.xts(c(68), order.by = as.Date(c('2016-07-17'))))
temps_july18 <- cbind(
  temp_max = as.xts(c(75), order.by = as.Date(c('2016-07-18'))),
  temp_mean = as.xts(c(70), order.by = as.Date(c('2016-07-18'))),
  temp_min = as.xts(c(65), order.by = as.Date(c('2016-07-18'))))
```

``` r
rbind(temps, temps_june30, temps_july17, temps_july18)
```

    Warning in rbind(deparse.level, ...): mismatched types: converting objects to
    numeric

               Temp.Max Temp.Mean Temp.Min
    2016-06-30       75        73       63
    2016-07-01       74        69       60
    2016-07-02       78        66       56
    2016-07-03       79        68       59
    2016-07-04       80        76       69
    2016-07-05       90        79       68
    2016-07-06       89        79       70
    2016-07-07       87        78       72
    2016-07-08       89        80       72
    2016-07-09       81        73       67
    2016-07-10       83        72       64
    2016-07-11       93        81       69
    2016-07-12       89        82       77
    2016-07-13       86        78       68
    2016-07-14       89        80       68
    2016-07-15       75        72       60
    2016-07-16       79        69       60
    2016-07-17       79        70       68
    2016-07-18       75        70       65

## Missingness

### Fill with last or previous observation

``` r
jan_march["2016-01-03"] <- NA
first(jan_march, "5 days")
```

                  [,1]
    2016-01-01  0.6105
    2016-01-02 -0.6426
    2016-01-03      NA
    2016-01-04  0.2418
    2016-01-05  0.9751

``` r
first(na.locf(jan_march), "5 days")
```

                  [,1]
    2016-01-01  0.6105
    2016-01-02 -0.6426
    2016-01-03 -0.6426
    2016-01-04  0.2418
    2016-01-05  0.9751

``` r
first(na.locf(jan_march, fromLast = T), "5 days")
```

                  [,1]
    2016-01-01  0.6105
    2016-01-02 -0.6426
    2016-01-03  0.2418
    2016-01-04  0.2418
    2016-01-05  0.9751

### Fill with linearly interpolated values with `na.approx()`

``` r
AirPass <- as.xts(AirPassengers)
AirPass <- cbind(missing = AirPass["1960"],
                 original = AirPass["1960"])
AirPass$missing["1960-03/1960-05"] <- NA
AirPass
```

             missing original
    Jan 1960     417      417
    Feb 1960     391      391
    Mar 1960      NA      419
    Apr 1960      NA      461
    May 1960      NA      472
    Jun 1960     535      535
    Jul 1960     622      622
    Aug 1960     606      606
    Sep 1960     508      508
    Oct 1960     461      461
    Nov 1960     390      390
    Dec 1960     432      432

``` r
na.approx(AirPass)
```

             missing original
    Jan 1960     417      417
    Feb 1960     391      391
    Mar 1960     427      419
    Apr 1960     463      461
    May 1960     499      472
    Jun 1960     535      535
    Jul 1960     622      622
    Aug 1960     606      606
    Sep 1960     508      508
    Oct 1960     461      461
    Nov 1960     390      390
    Dec 1960     432      432

## Lagging time series

For historical reasons in R, zoo uses a convention for the sign of k in
which negative values indicate lags and positive values indicate leads.
That is, in zoo lag(x, k = 1) will shift future values one step back in
time. This is inconsistent with the vast majority of the time series
literature, but is consistent with behavior in base R. xts implements
the exact opposite, namely for a positive k, the series will shift the
last value in time one period forward; this is consistent with
intuition, but quite different than zoo.

``` r
x <- xts(5:9, 
         order.by = seq(as.Date('2020-10-20'), 
                        length = 5, by = 'days'))
colnames(x) <- c('x')
x
```

               x
    2020-10-20 5
    2020-10-21 6
    2020-10-22 7
    2020-10-23 8
    2020-10-24 9

``` r
lead_x <- lag(x, k = -1)
names(lead_x) <- "lead_x"
lag_x <- lag(x, k = 1)
names(lag_x) <- "lag_x"
merge(lead_x, x, lag_x)
```

               lead_x x lag_x
    2020-10-20      6 5    NA
    2020-10-21      7 6     5
    2020-10-22      8 7     6
    2020-10-23      9 8     7
    2020-10-24     NA 9     8

## Differencing times series

``` r
# These are the same
diff(x, differences = 2)
diff(diff(x))
```

``` r
AirPass <- as.xts(AirPassengers)
```

Calculate by hand

``` r
diff_by_hand <- AirPass - lag(AirPass)
merge(head(diff_by_hand), head(diff(AirPass)))
```

             head.diff_by_hand. head.diff.AirPass..
    Jan 1949                 NA                  NA
    Feb 1949                  6                   6
    Mar 1949                 14                  14
    Apr 1949                 -3                  -3
    May 1949                 -8                  -8
    Jun 1949                 14                  14

First order 12 month difference

``` r
diff(AirPass, lag = 12, differences = 1)
```

             m.c.seq.row..seq.n...seq.col..drop...FALSE.
    Jan 1949                                          NA
    Feb 1949                                          NA
    Mar 1949                                          NA
    Apr 1949                                          NA
    May 1949                                          NA
    Jun 1949                                          NA
    Jul 1949                                          NA
    Aug 1949                                          NA
    Sep 1949                                          NA
    Oct 1949                                          NA
         ...                                            
    Mar 1960                                          13
    Apr 1960                                          65
    May 1960                                          52
    Jun 1960                                          63
    Jul 1960                                          74
    Aug 1960                                          47
    Sep 1960                                          45
    Oct 1960                                          54
    Nov 1960                                          28
    Dec 1960                                          27

# Apply and aggregate

## Find intervals by time

Locate the last observation of each year

``` r
endpoints(AirPass, on = "years")
```

     [1]   0  12  24  36  48  60  72  84  96 108 120 132 144

Every other week

``` r
endpoints(temps, on = "weeks")
```

    [1]  0  3 10 16

``` r
endpoints(temps, on = "weeks", k = 2)
```

    [1]  0 10 16

## Apply function by time period with `period.apply()`

Taking the weekly mean of your temps data

``` r
ep <- endpoints(temps, on = "weeks")
period.apply(temps[, "Temp.Mean"], INDEX = ep, FUN = colMeans)
```

               Temp.Mean
    2016-07-03  67.66667
    2016-07-10  76.71429
    2016-07-16  77.00000

## Apply function over intervals

`lapply()` and `split()`

``` r
temps_weekly <- split(temps, f = "weeks")
temps_weekly
```

    $`2016-07-01`
               Temp.Max Temp.Mean Temp.Min
    2016-07-01       74        69       60
    2016-07-02       78        66       56
    2016-07-03       79        68       59

    $`2016-07-04`
               Temp.Max Temp.Mean Temp.Min
    2016-07-04       80        76       69
    2016-07-05       90        79       68
    2016-07-06       89        79       70
    2016-07-07       87        78       72
    2016-07-08       89        80       72
    2016-07-09       81        73       67
    2016-07-10       83        72       64

    $`2016-07-11`
               Temp.Max Temp.Mean Temp.Min
    2016-07-11       93        81       69
    2016-07-12       89        82       77
    2016-07-13       86        78       68
    2016-07-14       89        80       68
    2016-07-15       75        72       60
    2016-07-16       79        69       60

Create a list of weekly means

``` r
lapply(temps_weekly, FUN = mean)
```

    $`2016-07-01`
    [1] 67.66667

    $`2016-07-04`
    [1] 77.04762

    $`2016-07-11`
    [1] 76.38889

## Endpoint selection

``` r
temps[endpoints(temps, "weeks")]
```

               Temp.Max Temp.Mean Temp.Min
    2016-07-03       79        68       59
    2016-07-10       83        72       64
    2016-07-16       79        69       60

## Converting periodicity

Convert from univariate to OHLC series

``` r
usd_eur <- xts(read.zoo("source/USDEUR.csv", sep = ",",
                        index.column = 1, header = T))
head(usd_eur)
```

                    x
    1999-01-04 1.1812
    1999-01-05 1.1760
    1999-01-06 1.1636
    1999-01-07 1.1672
    1999-01-08 1.1554
    1999-01-11 1.1534

``` r
head(to.period(usd_eur, period = "weeks"))
```

               usd_eur.Open usd_eur.High usd_eur.Low usd_eur.Close
    1999-01-08       1.1812       1.1812      1.1554        1.1554
    1999-01-15       1.1534       1.1698      1.1534        1.1591
    1999-01-22       1.1610       1.1610      1.1575        1.1582
    1999-01-29       1.1566       1.1577      1.1371        1.1371
    1999-02-05       1.1303       1.1339      1.1283        1.1283
    1999-02-12       1.1296       1.1331      1.1282        1.1282

``` r
head(to.period(usd_eur, period = "months", OHLC = F))
```

                    x
    1999-01-29 1.1371
    1999-02-26 1.0995
    1999-03-31 1.0808
    1999-04-30 1.0564
    1999-05-28 1.0422
    1999-06-30 1.0310

``` r
head(to.period(usd_eur, period = "years"))
```

               usd_eur.Open usd_eur.High usd_eur.Low usd_eur.Close
    1999-12-31       1.1812       1.1812      1.0016        1.0070
    2000-12-29       1.0155       1.0335      0.8270        0.9388
    2001-12-31       0.9465       0.9535      0.8370        0.8901
    2002-12-31       0.9031       1.0485      0.8594        1.0485
    2003-12-31       1.0361       1.2597      1.0361        1.2597
    2004-12-31       1.2592       1.3625      1.1801        1.3538

## Converting to a lower frequency

``` r
eq_mkt <- xts(read.zoo("source/eq_mkt.csv", sep = ",",
                       index.column = 1, head = T))
head(to.period(eq_mkt, period = "quarters"))
```

               eq_mkt.Open eq_mkt.High eq_mkt.Low eq_mkt.Close
    1997-03-31      0.0189      0.0189     0.0016       0.0016
    1997-06-30      0.0119      0.0189     0.0119       0.0165
    1997-09-30      0.0247      0.0247     0.0017       0.0202
    1997-12-31      0.0095      0.0095     0.0041       0.0066
    1998-03-31      0.0060      0.0179     0.0060       0.0179
    1998-06-30      0.0067      0.0108     0.0067       0.0108

``` r
head(to.quarterly(eq_mkt, name = "edhec",
                  indexAt = "firstof"))
```

               edhec.Open edhec.High edhec.Low edhec.Close
    1997-03-01     0.0189     0.0189    0.0016      0.0016
    1997-06-01     0.0119     0.0189    0.0119      0.0165
    1997-09-01     0.0247     0.0247    0.0017      0.0202
    1997-12-01     0.0095     0.0095    0.0041      0.0066
    1998-03-01     0.0060     0.0179    0.0060      0.0179
    1998-06-01     0.0067     0.0108    0.0067      0.0108

``` r
head(to.quarterly(eq_mkt, name = "edhec",
                  indexAt = "firstof"))
```

               edhec.Open edhec.High edhec.Low edhec.Close
    1997-03-01     0.0189     0.0189    0.0016      0.0016
    1997-06-01     0.0119     0.0189    0.0119      0.0165
    1997-09-01     0.0247     0.0247    0.0017      0.0202
    1997-12-01     0.0095     0.0095    0.0041      0.0066
    1998-03-01     0.0060     0.0179    0.0060      0.0179
    1998-06-01     0.0067     0.0108    0.0067      0.0108

``` r
head(to.quarterly(eq_mkt, name = "edhec"))
```

            edhec.Open edhec.High edhec.Low edhec.Close
    1997 Q1     0.0189     0.0189    0.0016      0.0016
    1997 Q2     0.0119     0.0189    0.0119      0.0165
    1997 Q3     0.0247     0.0247    0.0017      0.0202
    1997 Q4     0.0095     0.0095    0.0041      0.0066
    1998 Q1     0.0060     0.0179    0.0060      0.0179
    1998 Q2     0.0067     0.0108    0.0067      0.0108

``` r
edhec <- xts(read.zoo("source/edhec.csv", sep = ",",
                      head = T, index.column = 1))
head(edhec)
```

               Convertible.Arbitrage CTA.Global Distressed.Securities
    1997-01-31                0.0119     0.0393                0.0178
    1997-02-28                0.0123     0.0298                0.0122
    1997-03-31                0.0078    -0.0021               -0.0012
    1997-04-30                0.0086    -0.0170                0.0030
    1997-05-31                0.0156    -0.0015                0.0233
    1997-06-30                0.0212     0.0085                0.0217

## Rolling functions

Calculate a running month-to-date cumulative sum of a series.

``` r
edhec_years <- split(edhec, f = "years")
edhec_ytd <- lapply(edhec_years, FUN = cumsum)
edhec_xts <- do.call(rbind, edhec_ytd)
edhec_xts
```

               Convertible.Arbitrage CTA.Global Distressed.Securities
    1997-01-31                0.0119     0.0393                0.0178
    1997-02-28                0.0242     0.0691                0.0300
    1997-03-31                0.0320     0.0670                0.0288
    1997-04-30                0.0406     0.0500                0.0318
    1997-05-31                0.0562     0.0485                0.0551
    1997-06-30                0.0774     0.0570                0.0768
    1997-07-31                0.0967     0.1161                0.1002
    1997-08-31                0.1101     0.0688                0.1149
    1997-09-30                0.1223     0.0886                0.1499
    1997-10-31                0.1323     0.0788                0.1435
           ...                                                       
    2008-11-30               -0.3101     0.1355               -0.2133
    2008-12-31               -0.2924     0.1495               -0.2330
    2009-01-31                0.0491    -0.0016                0.0082
    2009-02-28                0.0655    -0.0047               -0.0040
    2009-03-31                0.0890    -0.0227               -0.0018
    2009-04-30                0.1390    -0.0367                0.0369
    2009-05-31                0.1968    -0.0154                0.0873
    2009-06-30                0.2209    -0.0301                0.1071
    2009-07-31                0.2820    -0.0313                0.1382
    2009-08-31                0.3135    -0.0259                0.1626

## Rolling standard deviation

``` r
rollapply(eq_mkt, width = 3, FUN = sd)
```

                         x
    1997-01-31          NA
    1997-02-28          NA
    1997-03-31 0.008650434
    1997-04-30 0.005501212
    1997-05-31 0.008702299
    1997-06-30 0.003557152
    1997-07-31 0.004215843
    1997-08-31 0.011656758
    1997-09-30 0.012189476
    1997-10-31 0.009287806
           ...            
    2008-11-30 0.027207046
    2008-12-31 0.032856100
    2009-01-31 0.036503333
    2009-02-28 0.006285168
    2009-03-31 0.006255398
    2009-04-30 0.003350124
    2009-05-31 0.008334467
    2009-06-30 0.008100206
    2009-07-31 0.006184928
    2009-08-31 0.001814754

# Index, attributes, time zones

``` r
temps <- xts(read.zoo("source/Temps.csv", sep = ",", header = T),
             tclass = c("POSIXct", "POSIXt"))
index(temps)[1:3]
```

    [1] "2016-07-01 UTC" "2016-07-02 UTC" "2016-07-03 UTC"

``` r
tclass(temps)
```

    [1] "POSIXct" "POSIXt" 

``` r
tzone(temps)
```

    [1] "UTC"

``` r
tformat(temps) <- "%b-%d-%Y"
head(temps)
```

    Warning: object timezone ('UTC') is different from system timezone ('')

                Temp.Max Temp.Mean Temp.Min
    Jul-01-2016       74        69       60
    Jul-02-2016       78        66       56
    Jul-03-2016       79        68       59
    Jul-04-2016       80        76       69
    Jul-05-2016       90        79       68
    Jul-06-2016       89        79       70

## Time zones

``` r
times <- as.POSIXct(c(
  "2021-01-29 06:34:41 GMT","2021-01-29 06:36:21 GMT",
  "2021-01-29 06:38:01 GMT","2021-01-29 06:39:41 GMT",
  "2021-01-29 06:41:21 GMT", "2021-01-29 06:43:01 GMT",
  "2021-01-29 06:44:41 GMT", "2021-01-29 06:46:21 GMT",
  "2021-01-29 06:48:01 GMT", "2021-01-29 06:49:41 GMT"))
times_xts <- xts(1:10, order.by = times, 
                 tzone = "America/Chicago")
head(times_xts)
```

    Warning: object timezone ('America/Chicago') is different from system timezone
    ('')

                        [,1]
    2021-01-29 07:34:41    1
    2021-01-29 07:36:21    2
    2021-01-29 07:38:01    3
    2021-01-29 07:39:41    4
    2021-01-29 07:41:21    5
    2021-01-29 07:43:01    6

``` r
tzone(times_xts) <- "Asia/Hong Kong"
head(times_xts)
```

    Warning: object timezone ('Asia/Hong Kong') is different from system timezone
    ('')

                        [,1]
    2021-01-29 13:34:41    1
    2021-01-29 13:36:21    2
    2021-01-29 13:38:01    3
    2021-01-29 13:39:41    4
    2021-01-29 13:41:21    5
    2021-01-29 13:43:01    6

## Determining periodicity

``` r
periodicity(temps)
```

    Daily periodicity from 2016-07-01 to 2016-07-16 

``` r
periodicity(edhec)
```

    Monthly periodicity from 1997-01-31 to 2009-08-31 

``` r
edhec_yearly <- to.yearly(edhec)
periodicity(edhec_yearly)
```

    Yearly periodicity from 1997-12-31 to 2009-08-31 

## Find number of periods

``` r
nmonths(edhec)
```

    [1] 152

``` r
nquarters(edhec)
```

    [1] 51

``` r
nyears(edhec)
```

    [1] 13

## Secret index

Access the underlying integer of the index.

``` r
.index(temps)
```

     [1] 1467331200 1467417600 1467504000 1467590400 1467676800 1467763200
     [7] 1467849600 1467936000 1468022400 1468108800 1468195200 1468281600
    [13] 1468368000 1468454400 1468540800 1468627200
    attr(,"tzone")
    [1] "UTC"
    attr(,"tclass")
    [1] "POSIXct" "POSIXt" 
    attr(,"tformat")
    [1] "%b-%d-%Y"

More usefully: .indexday(), .indexmon(), .indexyear(), and more.

In this exercise, you’ll take a look at the weekend weather in our
pre-loaded temps data using the .indexwday() command.

``` r
.indexwday(temps)
```

     [1] 5 6 0 1 2 3 4 5 6 0 1 2 3 4 5 6

Get the weekends

``` r
index <- which(.indexwday(temps) == 0 | .indexwday(temps) == 6)
temps[index]
```

    Warning: object timezone ('UTC') is different from system timezone ('')

                Temp.Max Temp.Mean Temp.Min
    Jul-02-2016       78        66       56
    Jul-03-2016       79        68       59
    Jul-09-2016       81        73       67
    Jul-10-2016       83        72       64
    Jul-16-2016       79        69       60

## Modifying timestamps

For example, to ensure all timestamps are unique, or to reduce precision
to a fixed interval.

``` r
make.index.unique(x, eps = 1e-4)  # Perturb
```

               x
    2020-10-20 5
    2020-10-21 6
    2020-10-22 7
    2020-10-23 8
    2020-10-24 9

``` r
make.index.unique(x, drop = TRUE) # Drop duplicates
```

               x
    2020-10-20 5
    2020-10-21 6
    2020-10-22 7
    2020-10-23 8
    2020-10-24 9

``` r
align.time(x, n = 60) # Round to the minute
```

               x
    2020-10-20 5
    2020-10-21 6
    2020-10-22 7
    2020-10-23 8
    2020-10-24 9

``` r
z <- xts(read.zoo('source/z.csv', header = F, index.column = c(1, 2)))
```

    Warning in zoo(rval3, ix): some methods for "zoo" objects do not work if the
    index entries in 'order.by' are not unique

``` r
index(z)
```

     [1] "2021-01-30 21:31:15 MST" "2021-01-31 06:22:20 MST"
     [3] "2021-01-31 06:22:20 MST" "2021-02-01 08:55:51 MST"
     [5] "2021-02-02 13:44:53 MST" "2021-02-03 21:47:46 MST"
     [7] "2021-02-04 04:50:25 MST" "2021-02-05 21:33:36 MST"
     [9] "2021-02-05 21:33:36 MST" "2021-02-06 22:40:14 MST"
    [11] "2021-02-07 15:51:28 MST" "2021-02-08 15:05:50 MST"

Perturb

``` r
z_unique <- make.index.unique(z, eps = 1e-6)
```

    Warning in make.index.unique.xts(z, eps = 1e-06): index value is unique but
    will be replaced; it is less than the cumulative epsilon for the preceding
    duplicate index values

``` r
index(z_unique)
```

     [1] "2021-01-30 21:31:15 MST" "2021-01-31 06:22:20 MST"
     [3] "2021-01-31 06:22:20 MST" "2021-02-01 08:55:51 MST"
     [5] "2021-02-02 13:44:53 MST" "2021-02-03 21:47:46 MST"
     [7] "2021-02-04 04:50:25 MST" "2021-02-05 21:33:36 MST"
     [9] "2021-02-05 21:33:36 MST" "2021-02-06 22:40:14 MST"
    [11] "2021-02-07 15:51:28 MST" "2021-02-08 15:05:50 MST"

``` r
is.index.unique(z_unique)
```

    [1] TRUE

Remove duplicates

``` r
z_dup <- make.index.unique(z, drop = T)
index(z_dup)
```

     [1] "2021-01-30 21:31:15 MST" "2021-01-31 06:22:20 MST"
     [3] "2021-02-01 08:55:51 MST" "2021-02-02 13:44:53 MST"
     [5] "2021-02-03 21:47:46 MST" "2021-02-04 04:50:25 MST"
     [7] "2021-02-05 21:33:36 MST" "2021-02-06 22:40:14 MST"
     [9] "2021-02-07 15:51:28 MST" "2021-02-08 15:05:50 MST"

Round to the nearest hour

``` r
z_round <- align.time(z, n = 3600)
index(z_round)
```

     [1] "2021-01-30 22:00:00 MST" "2021-01-31 07:00:00 MST"
     [3] "2021-01-31 07:00:00 MST" "2021-02-01 09:00:00 MST"
     [5] "2021-02-02 14:00:00 MST" "2021-02-03 22:00:00 MST"
     [7] "2021-02-04 05:00:00 MST" "2021-02-05 22:00:00 MST"
     [9] "2021-02-05 22:00:00 MST" "2021-02-06 23:00:00 MST"
    [11] "2021-02-07 16:00:00 MST" "2021-02-08 16:00:00 MST"
