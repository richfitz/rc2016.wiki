Compiling from within R

```
system2(file.path(R.home(), "bin", "R"), c("CMD", "SHLIB", "hello.c"))
```

```c
#include <R.h>
#include <Rinternals.h>
#include <Rmath.h>

SEXP hello_world() {
  GetRNGstate();
  double ret = rcauchy(0, 1);
  PutRNGstate();
  return ScalarReal(ret);
}
```