You should do yourself a favor and make your code readable. At first it might appear strange, but code is read more often than it is written! Therefore taking the few seconds for formatting will in general pay off later on.

In all languages, you should take care of indentation and try to put spaces around operators.

# Example

Take the following example. It is the same R code, in the first one, there is not a single space and no indendation.

```R
for(i in 1:100){
printed<-FALSE
if(i%%3==0){
cat("Fizz")
printed<-TRUE}
if(i%%5==0){
cat("Buzz")
printed<-TRUE}
if(!printed){
cat(i)}
cat('\n')}
```

In this one, I have put spaces wherever I can to make it more readable:

```R
for (i in 1:100) {
    printed <- FALSE

    if (i %% 3 == 0) {
        cat("Fizz")
        printed <- TRUE
    }
    if (i %% 5 == 0) {
        cat("Buzz")
        printed <- TRUE
    }

    if (!printed) {
        cat(i)
    }

    cat('\n')
}
```

# Language specific

For Python, you can take a look at the [PEP 8](https://www.python.org/dev/peps/pep-0008/).

For C++, just use `clang-format`. That is hands-down the best formatting code for C and C++ code.