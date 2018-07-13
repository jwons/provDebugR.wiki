### debug.from.line() can be used to examine the variables that exist in a script on a line-by-line basis.

An example script:
```{r}
x <- data.frame(1:5, 6:10)
y <- 2
z <- 3 + y

y <- "a test"

j <- list("another test", 5L, 6.5)

warning.trace <- function(x, forward = F) {
  return(df1)
}

source("./inst/testdata/test3.R")
```

Calling `debug.from.line()` with no parameters will return the state of all variables at the end of execution. For the example script above, the following would be returned:

Calling the function on a single line, `debug.from.line(3)`, or multiple lines, `debug.from.line(1:3, 7)` will return a list of data frames, containing the variables referenced on each inputed line:


