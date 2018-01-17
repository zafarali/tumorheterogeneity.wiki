note that `genotypes->index` is the index of the genome in the genotypes file (not the original ID)

cells:
```
%d %d %d %u
x y z genotypes->index
```

genotypes:

```
%d %d %d %d %d ...
oid prev res drvs number allsnps...
```

note that "oid" here is irrelevant as it was just the position in the original array. What we need is the actual line number that corresponds to `genotypes->index`
