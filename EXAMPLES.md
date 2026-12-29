# jaqap examples

Worked examples for jaqap: each one shows a small input with a encoding watch problem and the exact report it produces.

## Example 1

```
$ jaqap sample1.txt
jaqap: element 1: warn (encoding watch)
```

Exit status: 1.

## Example 2

```
$ jaqap sample2.txt
jaqap: element 2: fix (encoding watch)
```

Exit status: 1.

## Example 3

```
$ jaqap sample3.txt
jaqap: element 3: ok (encoding watch)
```

Exit status: 0.

