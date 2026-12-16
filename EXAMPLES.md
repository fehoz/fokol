# fokol examples

Worked examples for fokol: each one shows a small input with a retry after problem and the exact report it produces.

## Example 1

```
$ fokol sample1.txt
fokol: request 1: ok (retry after)
```

Exit status: 0.

## Example 2

```
$ fokol sample2.txt
fokol: request 2: ok (retry after)
```

Exit status: 0.

## Example 3

```
$ fokol sample3.txt
fokol: request 3: warn (retry after)
```

Exit status: 1.

