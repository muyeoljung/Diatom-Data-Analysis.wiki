
# Introduction

Government Diatom Data set, provided by the ministry of Environment is
available to download at here (Water System). However, the data has a
few issues in directly using it.

The original data

# Data Process and reformatting

## Import and process

``` r
GV_D <- read_xls("J:/Rex/Gov_Diatom_20091-20182_Species List.xls")
GV_D <- GV_D[-1,-1] # Remove Korean column names and numbering
GV_D <- GV_D %>% select(-6) # Remove Korean Species Name
GV_D$Density <- as.numeric(GV_D$Density) # Nemericalise Density

summary(GV_D)
```

    ##      Year           Half.Of.Year         Bio.Code        
    ##  Length:18199       Length:18199       Length:18199      
    ##  Class :character   Class :character   Class :character  
    ##  Mode  :character   Mode  :character   Mode  :character  
    ##                                                          
    ##                                                          
    ##                                                          
    ##  Bio.Code.Name        Species             Density       
    ##  Length:18199       Length:18199       Min.   :      1  
    ##  Class :character   Class :character   1st Qu.:    118  
    ##  Mode  :character   Mode  :character   Median :    415  
    ##                                        Mean   :   7238  
    ##                                        3rd Qu.:   1709  
    ##                                        Max.   :8893589

``` r
head(GV_D)
```

    ## # A tibble: 6 x 6
    ##   Year  Half.Of.Year Bio.Code Bio.Code.Name Species                 Density
    ##   <chr> <chr>        <chr>    <chr>         <chr>                     <dbl>
    ## 1 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes convergens   1208500
    ## 2 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes laevis          2306
    ## 3 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes lanceolata      2306
    ## 4 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes laterostrata    2306
    ## 5 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes minutissima   269837
    ## 6 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Amphora pediculus          2306

## Converting to Percentage from Density

Because of the data format in original data set, which was density, it
should be converted to Percentage so that relative abundance of species
at sample can be obtained. These percentage will be subsequently used in
analysis.

``` r
Per_GV_D <- GV_D %>% group_by(Year, Half.Of.Year, Bio.Code) %>%
  mutate(Percent = as.numeric(Density) / sum(as.numeric(Density))*100)
Per_GV_D$Percent <- round(Per_GV_D$Percent, digits = 1) # Rounding Percentage

Per_GV_D %>% group_by(Year, Half.Of.Year, Bio.Code) %>% summarise(Percent=sum(Percent)) # Check the results
```

    ## # A tibble: 613 x 4
    ## # Groups:   Year, Half.Of.Year [20]
    ##    Year  Half.Of.Year Bio.Code Percent
    ##    <chr> <chr>        <chr>      <dbl>
    ##  1 2009  1            2001G090    98.5
    ##  2 2009  1            2002G098   101. 
    ##  3 2009  1            2003G078   101. 
    ##  4 2009  1            2004G068    99.6
    ##  5 2009  1            2005G039   100. 
    ##  6 2009  1            2005G066    99.1
    ##  7 2009  1            2006G050    99.6
    ##  8 2009  1            2007G070    99.9
    ##  9 2009  1            2008G062   101. 
    ## 10 2009  1            2008G064   100. 
    ## # ... with 603 more rows

## Save the result

``` r
head(Per_GV_D)
```

    ## # A tibble: 6 x 7
    ## # Groups:   Year, Half.Of.Year, Bio.Code [1]
    ##   Year  Half.Of.Year Bio.Code Bio.Code.Name Species         Density Percent
    ##   <chr> <chr>        <chr>    <chr>         <chr>             <dbl>   <dbl>
    ## 1 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes con~ 1208500    77.4
    ## 2 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes lae~    2306     0.1
    ## 3 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes lan~    2306     0.1
    ## 4 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes lat~    2306     0.1
    ## 5 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Achnanthes min~  269837    17.3
    ## 6 2009  1            2001G090 B<U+B099><U+B3D9><U+AC15>6      Amphora pedicu~    2306     0.1

``` r
summary(Per_GV_D)
```

    ##      Year           Half.Of.Year         Bio.Code        
    ##  Length:18199       Length:18199       Length:18199      
    ##  Class :character   Class :character   Class :character  
    ##  Mode  :character   Mode  :character   Mode  :character  
    ##                                                          
    ##                                                          
    ##                                                          
    ##  Bio.Code.Name        Species             Density           Percent      
    ##  Length:18199       Length:18199       Min.   :      1   Min.   : 0.000  
    ##  Class :character   Class :character   1st Qu.:    118   1st Qu.: 0.300  
    ##  Mode  :character   Mode  :character   Median :    415   Median : 0.700  
    ##                                        Mean   :   7238   Mean   : 3.368  
    ##                                        3rd Qu.:   1709   3rd Qu.: 2.300  
    ##                                        Max.   :8893589   Max.   :94.800

``` r
# Save the result
write_csv(Per_GV_D, "J:/Rex/Gov_Diatom_Percentage.csv")
```

