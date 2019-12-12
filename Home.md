# Piping with R Tutorial 
_(Marc Schwenzer <m.schwenzer@uni-tuebingen.de>)_

Pipes in R (as used in `magrittr` and `dplyr`-Packages) are a way to write cleaner code and often a time saver. I here document some convenient and a bit tricky ways to use them.

## Using the assignment to the right operator instead of the left `->`
Code IMO is the most readable if follows a strict input - modification - output - Logic.
The right assignment operator does exactly the same as the usual assignment to the left operator `<-`
input %>%  do_something_with  -> new_obj 


##  Avoiding the double specification of objects when using references
Let's say we want to make the last element of an vector `a_vector` the first:
We would first have to select the last element `length(a_vector`) followed by the element 1 to the last `(1 : length(a_vector -1)`:

    1:10 -> a_vector
    a_vector [c(length (a_vector  , (1: length(a_vector -1) ]

Pipes can shorten this to:

     1:10 %>% .[c(length(.),1:(length(.)-1))]

## Adding Attributes to objects
Adding attributes to objects is a bit tricky, but works well when using the setting function of `attr` (`<-attr`).
Let's say we want to change the names of a list

      c(1,2,3) %>% `<-attr` ('names',
                              c('one','two','three'))

