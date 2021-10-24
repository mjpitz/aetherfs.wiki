```
aetherfs pull [options] <path> [dataset...]
```

To pull a dataset from AetherFS, callers need to provide a path where the dataset will be downloaded into, and a list of
datasets to download. AetherFS downloads datasets into directories named after the tag (`<name>.<tag>`) within the
provided output directory.
