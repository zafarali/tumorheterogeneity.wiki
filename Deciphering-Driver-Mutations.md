Turns out the saving of driver mutations isn't as clear as just saving the SNP ID.
```python
L_PM = (1<<30) - 1
DRIVER_PM = (1 << 30)
```
For example:
When we draw a SNP `L`. If it is a driver mutation we save it in the genome with the following transformation:
```x=L | DRIVER_PM```

To return it back to L we do the reverse:

```x & L_PM```

To check if it were actually a driver we us the value x as follows:

``` x & DRIVER_PM ```

Example:

Consider `SNPs = [56, 344, 2027, 1073743886]`. In this case `1073743886` is the driver mutation. It is saved as `2062` in the abundances file.

To check which mutations are driver:
```python
map(lambda x: x&DRIVER_PM, [56, 344, 2027, 1073743886])
# Out: [0, 0, 0, 1073741824] 
```
Correctly identifying the Driver PM. 

To get the original SNP IDs for all the mutations:
```python
map(lambda x: x&L_PM, [56, 344, 2027, 1073743886])
# Out: [56, 344, 2027, 2062]
```
However, note that in this form, we no longer know which mutations are driver as we cannot just naively apply the forward transformation to all SNPS: `2062 | DRIVER_PM`

![13340720_10153562664132478_127056865_o](https://cloud.githubusercontent.com/assets/6295292/15755509/22fcf85c-28cb-11e6-994e-0cdbdc1ed49f.jpg)
