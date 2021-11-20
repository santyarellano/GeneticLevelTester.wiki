> DISCLAIMER! If you are looking forward to learn how to learn how a genetic algorithm works, please feel free to check out this [this guy's video](https://www.youtube.com/watch?v=9zfeTw-uFCw&list=PLRqwX-V7Uu6bJM3VgzjNV5YxVxUwzALHV), or his book: [The Nature Of Code](https://natureofcode.com/). He explains things way better than me and who knows, maybe you'll find some other cool things in his book so go check it out 😉.

Now that that's out of the way, I'll focus on explaining **MY GENETIC ALGORITHM**, not how they work in general as I'll assume you already know that, but how I applied the common techniques into it. These consist mainly in these parts:

1. The "brains" of our instances.
2. Creating the population.
3. The fitness functions (deciding which genes survive).
4. Creating and mutating babies.

> You should know that I am far from being an expert in genetic algorithms, in fact this was my first time doing one, so take that into account if you believe I did things in a very simple or inefficient way.

## The Brains Of Our Instances 🧠 
For this project, the genes or "brains" or our little players will be a series (array) of instructions, consisting only in one of these options: go left, go right, do nothing, or jump. Each frame our players will execute one of this instructions until they have gone through all of the instructions they had. For example, this could be a tiny brain for one of our instances:

`[left, left, jump, right, jump, jump, jump, left, nothing, jump]`

Obviously this won't get our players far from their starting point, that's why we're using brains of size 400 or more for our tests, however even then they will not get far from their starting point, because (as you might have guessed it), they are just doing some random stuff at the beginning (if you run the project, you'll see what I mean during the first generations). That's why we need to determine who was the best player and who will be able to pass on their genes to the next generation. But first, let's go real quick over how we create our population.

## Creating Our Population 🏭 
In order to make some progress in how our players go through the level, we need not one or two players, but a bunch of them, enough to have some diversity and pick the best of the best, we need to choose the Michael Phelps or Jordan of each generation to create new and improved babies, and in order to get that, we need to have some really bad players out there too, so let's create a minimum of 100 per generation. 

Now, remember I said I was no expert in genetic algorithms? Well, while I was developing this I noticed that the fitness function (what we'll use to choose our best players) wasn't enough, the new babies usually were worse than their parents, so I decided to keep N (the ELITISM_RATION you can find in the settings file) best players of the past generation just in case the babies mutated in a wrong way. (I saw this is a common technique but I'm not sure this was the best course of action).

And now that we know how to create our population, we can go and check how we choose the best players.

## Our Fitness Functions 🦾 

Yes, functions, in plural. I'll go over why we're using 2 fitness functions instead of just one but first let's just dive into our first function.

### Fitness based on distance
This one is pretty obvious, our first fitness function is just choosing our players based on how close they got to the goal. The ones who got really close have more chances of reproducing than the ones who ended up right where they started. Simple.

Yet, there was a problem with this, and it was that in levels where players could fall in the mid-point it took hundreds of generations for them to learn how to get over that hole, because their brains were too small and in such cases, the act of them jumping over a hole solely depended on the natural mutation of the babies, not on the genes they got from their parents. 

One solution to this problem could be only to increase the size of the brain of our players, but this meant that the computation of each generation would take longer and there was no point on making it taking more time when the total time would be about the same if we just let them be for hundreds of generations trying to make that jump.

The solution I came up with (a pretty hacky way to do it, I believe) was swapping the fitness function every N generations. 

### Fitness based on steps 🦶 
In order to improve the chances of our players to jump over that hole (or obstacle) I decided to use another fitness function, one in which we kept track of where the best player got in the past generation, and determine the fitness of our players based on how many steps they took to get to that point. If they took less steps it meant they were improving and therefore they became more capable of reproducing, this way they were able to make that jump in no time without sacrificing computational power.

And that's it, our 2 functions to improve our population, we just iterate over those 2 every N generations until they get to the goal. Once they get to the goal we rely solely on how many steps they took.

## Creating And Mutating Babies 👶 
Now that we now how to choose our parents, we'll just use a regular crossing-genes technique to create the brain of our new babies, once that's done, we'll choose some steps on their brain and change them to a new random type of step (this mutation rate can be found in the settings file).

And that's it! That's our genetic algorithm!