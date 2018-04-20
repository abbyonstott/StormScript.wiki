External Libraries are called with the `lib` function which is formatted like `lib name;` -WITHOUT THE FILE EXTENSION BECAUSE IT MUST BE .stslib.

Ex:

library.stslib:
```
str x: "hi";
```

main.sts:
```
lib library;

do {
    out x;
};
```