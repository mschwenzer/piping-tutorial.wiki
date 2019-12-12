# Piping with R Tutorial 
_(Marc Schwenzer <m.schwenzer@uni-tuebingen.de>)_

## Adding Attributes to objects
Adding attributes to objects is a bit tricky, but works well when using the setting function for attr.
Let's say we want to change the names of a list

      c(1,2,3) %>% `<-attr('names,c('one','two','three'))` 

