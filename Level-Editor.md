In order to test a level we need to create first our levels, right? So just to make it simple and fast (for development, not for level design) I created the file [level.csv](https://github.com/santyarellano/GeneticLevelTester/blob/master/level.csv), which is just a csv file containing one value of these in each cell:

> 0. Means empty space.
> 1. Means floor/wall tile.
> 8. Means goal/trophy.
> 9. Means player spawn point.

And that's it! Obviously we read that file and create objects based on the position of each cell, etc. But that's the core of it. It's a really simple way to create levels but also quite limited, so maybe in the future I'll change it to a more complex way of creating levels, yet I want to make it in a graphical interface first, keep an eye out on this page for that update!