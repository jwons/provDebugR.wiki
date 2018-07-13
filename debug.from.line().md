### debug.from.line() can be used to examine the variables that exist in a script on a line-by-line basis.

A sample script:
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

![](https://www.google.com/imgres?imgurl=https://upload.wikimedia.org/wikipedia/commons/thumb/1/1b/R_logo.svg/2000px-R_logo.svg.png&imgrefurl=https://en.wikipedia.org/wiki/R_(programming_language)&h=1550&w=2000&tbnid=E7dAPdBTgUkDkM:&q=r+code&tbnh=155&tbnw=200&usg=__cfoejSarjqkPb3jHFg1NR3JdzA4%3D&vet=12ahUKEwia_b32lZ3cAhVoQt8KHTqnAecQ_B0wEnoECAsQCQ..i&docid=c0vBfHs76MsgxM&itg=1&sa=X&ved=2ahUKEwia_b32lZ3cAhVoQt8KHTqnAecQ_B0wEnoECAsQCQ)

Calling the function on a single line, `debug.from.line(3)`, or multiple lines, `debug.from.line(1:3, 6)` will return a list of data frames, containing the variables referenced on each inputed line:



In order to examine the state of all variables up to a line in the script, set `state = TRUE`. For example, `debug.from.line(4, state = TRUE)` will return the following: