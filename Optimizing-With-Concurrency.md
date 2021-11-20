If you run the project, you might notice that even though it's not insanely slow to run, it does take some time to go through each generation, specially if you increase the brain size or the population size in the settings file. In order to improve the performance of the project there are 2 approaches I tried, one is with **Concurrency** and the other one is **Parallelism**. In this module we'll go through how I tried to use concurrency in this project.

## What Is Concurrency?
Do you know what concurrency is? Well, good for you, 'cause I didn't, at least not well enough. If you do know what concurrency is (or more specifically how is it different from parallelism) you might know already why this didn't improve the performance of the project (sorry for the spoiler).

For those who don't know what the difference between them, here it is in as few words as I can put it:

When we want to do multiple things at the same time we use parallelism. On the other hand when we want to **work** on multiple things, but we just want to make progress on one, then other and so on, instead of actually having them running at the same time, we use concurrency.

So now you have it, that's why it won't be faster (it's even slower) than the sequential algorithm, because all we're doing is changing the order of how we do things, but we're doing one at a time anyway.

Either way, I decided to write the concurrency part of it in hopes of me being wrong.

> Please check [this resource](https://www.geeksforgeeks.org/difference-between-concurrency-and-parallelism/) to learn more about the concurrency and parallelism.

## Applying Concurrency

First of all, we need to identify which part of the problem could benefit out of concurrency (or parallelism). If you have gone through the algorithm, you'll notice that the heaviest part of the problem is updating (aka, moving, and checking collisions) our instances. If you do the math you'll notice that if we have 100 instances being part of our population, and that we have around 50 tiles in our level, that means we're checking 5,000 times for collision each time we call our `update()` function, which is around 60 times per second when we're rendering (if you've gone through the settings file, you'll notice you can disable the rendering, which means the algorithm runs much faster). 