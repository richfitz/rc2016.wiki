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
dyn.load("hello.so") # or dyn.load("hello.dll") on windows
.Call("hello_world", PACKAGE="hello")
dyn.unload("hello.so") # or hello.dll on windows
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

```
SEXP hello_world3(SEXP n) {
  if (LENGTH(n) != 1) {
    error("expected a scalar for n");
  }
  n = PROTECT(coerceVector(n, INTSXP));
  int nn = INTEGER(n)[0];
  if (nn == NA_INTEGER) {
    error("n must not be missing");
  }
  SEXP ret = PROTECT(allocVector(REALSXP, nn));
  double *r = REAL(ret);
  
  GetRNGstate();
  for (int i = 0; i < nn; ++i) {
    r[i] = rcauchy(0, 1);
  }
  PutRNGstate();
  
  UNPROTECT(2);
  return ret;
}
```

# Creating packages

```
devtools::create("~/Documents/testing2")
setwd("~/Documents/testing2")
devtools::use_rcpp()
```

In an R file in R/

```r
#' @useDynLib testing
#' @import Rcpp
NULL
```

Then run

```
devtools::document()
# should see "Writing NAMESPACE" the first time
devtools::load_all()
```

# Hello world in C++

```
// [[Rcpp::export]]
std::vector<double> hello_world2(int n) {
  std::vector<double> ret(n);
  for (int i = 0; i < n; ++i) {
    ret[i] = R::rcauchy(0, 1);
  }
  return ret;
}

// [[Rcpp::export]]
Rcpp::NumericVector hello_world3(int n) {
  Rcpp::NumericVector ret(n);
  for (int i = 0; i < n; ++i) {
    ret[i] = R::rcauchy(0, 1);
  }
  return ret;
}

// [[Rcpp::export]]
Rcpp::NumericVector hello_world4(int n) {
  return Rcpp::rcauchy(n, 0, 1);
}
```

# Estimating pi

```r
pi_sample <- function(n) {
  tot <- 1L
  for (i in seq_len(n)) {
    xy <- runif(2L)
    if (sum(xy * xy) <= 1) {
      tot <- tot + 1
    }
  }
  4 * tot / n
}
```

# install from github

https://github.com/richfitz/testing/blob/master/R/pi.R

```
devtools::install_github("richfitz/testing")
```