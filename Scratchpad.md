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

```
SEXP hello_world2(SEXP n) {
  int nn = INTEGER(n)[0];
  SEXP ret = PROTECT(allocVector(REALSXP, nn));
  double *r = REAL(ret);
  
  GetRNGstate();
  for (int i = 0; i < nn; ++i) {
    r[i] = rcauchy(0, 1);
  }
  PutRNGstate();
  
  UNPROTECT(1);
  return ret;
}
```