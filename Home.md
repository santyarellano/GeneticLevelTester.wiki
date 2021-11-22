Welcome to the GeneticLevelTester wiki!

As the name of the project says, this is a Genetic Level Tester.
In few words, what this project does is allow a user to design a 2D platformer level, and check if it is doable and it's difficulty through a genetic algorithm (the number of generations it takes to reach the goal should be the measurement to define the difficulty. The more generations it takes, the more difficult the level is).

## Why test game levels with genetic algorithms? (THEORY)

For those of us who like game development, we probably all know that history is full of games that failed because they were either too easy or too difficult. Usually that is fixed with testing teams or releasing some beta/alpha builds, but when it comes to indie game development it is quite common that the developers are the ones who test the games (and design it, produce it, promote it, etc.), so this raises a question (coming from experience), do these developers get so good at playing their own game that their opinion on difficulty/challenge stops being irrelevant? I believe they do. If you need some proof of that you can check out the comments on my 2 published games: [Kings of Wings](https://store.steampowered.com/app/1162820/Kings_Of_Wings/), and [Galaxy Boy](https://play.google.com/store/apps/details?id=com.ssamdev.galaxyboy&hl=en&gl=US). You don't have to go too far down the comments to notice that to a lot of people they are either too difficult or too easy.

So, how do we solve that problem? with a genetic algorithm!

## Getting a quantifiable value to measure the difficulty of our levels

As I mentioned above, using a genetic algorithm can be handy to get a number on how difficult or easy was our level. Let's take for example this level.

![a simple level](https://github.com/santyarellano/GeneticLevelTester/blob/master/wiki_src/simple_level.png)

Looks easy, right?
Well, it took 67 generations to our genetic algorithm to reach that goal. Is it too few? Too many? Let's compare with a level which is obviously more difficult than going in a straight line towards the goal.

![screenshot of level tester running.](https://github.com/santyarellano/GeneticLevelTester/blob/master/wiki_src/screenshot.png)

Now it took 631 generations. And as you can see we now have a metric reference for us to decide if our levels are easy, medium or hard.

***


Before diving into the documentation, you should go through the [quick start](https://github.com/santyarellano/GeneticLevelTester/wiki/Quick-Start) to make sure you have all the libraries the project uses.

I'll divide the documentation of this project in modules so you can go and read about the parts that you care about. Here are the modules of the project (although you can find them in the right side panel of this wiki):

* [The Level Editor](https://github.com/santyarellano/GeneticLevelTester/wiki/Level-Editor)
* [The Settings File](https://github.com/santyarellano/GeneticLevelTester/wiki/The-Settings-File)
* [The Genetic Algorithm](https://github.com/santyarellano/GeneticLevelTester/wiki/The-Genetic-Algorithm)
* [Attempting to optimize performance with concurrency](https://github.com/santyarellano/GeneticLevelTester/wiki/Optimizing-With-Concurrency)
* [Attempting to optimize performance with parallelism](https://github.com/santyarellano/GeneticLevelTester/wiki/Optimizing-With-Parallelism)


> Remember this project is using Python 3 as main language and that some libraries are required, [see here](https://github.com/santyarellano/GeneticLevelTester/wiki/Quick-Start) how to get it working before modifying anything.