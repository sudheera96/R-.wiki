**Histogram of hwy mpg values:**

In [11]:

ggplot(mpg,aes(x=hwy)) + geom_histogram(bins=20,fill='red',alpha=0.5)
![](https://drive.google.com/file/d/12Nsc6iaPgRFR0OAS1x1xMV1Z9_3iXjup/view?usp=sharing)

[]!https://drive.google.com/file/d/12Nsc6iaPgRFR0OAS1x1xMV1Z9_3iXjup/view?usp=sharing

**Barplot of car counts per manufacturer with color fill defined by cyl count**

In [23]:

ggplot(mpg,aes(x=manufacturer)) + geom_bar(aes(fill=factor(cyl))) + theme_gdocs()

https://drive.google.com/open?id=1FqdL81iiaJCh3ANw6d1fHEeiCrRniLBj

**Switch now to use the txhousing dataset that comes with ggplot2**

In [54]
head(txhousing)
Out[54]:

# A tibble: 6 x 9

  city     year month sales    volume median listings inventory  date
  <chr>   <int> <int> <dbl>     <dbl>  <dbl>    <dbl>     <dbl> <dbl>
1 Abilene  2000     1   72.  5380000. 71400.     701.      6.30 2000.
2 Abilene  2000     2   98.  6505000. 58700.     746.      6.60 2000.
3 Abilene  2000     3  130.  9285000. 58100.     784.      6.80 2000.
4 Abilene  2000     4   98.  9730000. 68600.     785.      6.90 2000.
5 Abilene  2000     5  141. 10590000. 67300.     794.      6.80 2000.
6 Abilene  2000     6  156. 13910000. 66900.     780.      6.60 2000.

**Create a scatterplot of volume versus sales. Afterwards play around with alpha and color arguments to clarify information**.

In [74]:

pl <- ggplot(txhousing,aes(x=sales,y=volume)) + geom_point(color='blue',alpha=0.5)
print(pl)

Warning message:
: Removed 568 rows containing missing values (geom_point).

https://drive.google.com/open?id=1u0l8UDoJqEc-yMtlUxZZ1kJzk5o7Tq-W

**Add a smooth fit line to the scatterplot from above. Hint: You may need to look up geom_smooth()**
In [87]:
pl + geom_smooth(color='red')

Warning message:
: Removed 568 rows containing non-finite values (stat_smooth).Warning message:
: Removed 568 rows containing missing values (geom_point).

https://drive.google.com/open?id=1bOgpOkX8aFMelbNyLHTYdPuhK1UoLAyn






