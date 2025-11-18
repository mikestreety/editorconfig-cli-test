# `editorconfig-cli` Minimal reproduction

1. `git clone`
2. `composer i`
3. `./vendor/bin/ec` - Note output
4. `docker run --rm --volume=$PWD:/check mstruebing/editorconfig-checker`

## editorconfig-cli output

```
Found 4 files to scan.
Starting scan...
 4/4 [==================================================] 100%

/test.scss [1]
 * Line 4: Expected indention style "tab" but found "spaces"
```

## docker output

```
test.scss:
        4: Wrong indentation type(spaces instead of tabs)
        8: Wrong indentation type(spaces instead of tabs)
        11: Wrong indentation type(spaces instead of tabs)

3 errors found
```
