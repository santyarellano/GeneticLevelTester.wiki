If you run the project, you might notice that even though it's not insanely slow to run, it does take some time to go through each generation, specially if you increase the brain size or the population size in the settings file. In order to improve the performance of the project there are 2 approaches I tried, one is with **Concurrency** and the other one is **Parallelism**. In this module we'll go through how I tried to use concurrency in this project.

## What Is Concurrency?
Do you know what concurrency is? Well, good for you, 'cause I didn't, at least not well enough. If you do know what concurrency is (or more specifically how is it different from parallelism) you might know already why this didn't improve the performance of the project (sorry for the spoiler).

For those who don't know what the difference between them, here it is in as few words as I can put it:

When we want to do multiple things at the same time we use parallelism. On the other hand when we want to **work** on multiple things, but we just want to make progress on one, then other and so on, instead of actually having them running at the same time, we use concurrency.

So now you have it, that's why it won't be faster (it's even slower) than the sequential algorithm, because all we're doing is changing the order of how we do things, but we're doing one at a time anyway.

Either way, I decided to write the concurrency part of it in hopes of me being wrong.

> Please check [this resource](https://www.geeksforgeeks.org/difference-between-concurrency-and-parallelism/) to learn more about the concurrency and parallelism.

## Applying Concurrency

First of all, we need to identify which part of the problem could benefit out of concurrency (or parallelism). If you have gone through the algorithm, you'll notice that the heaviest part of the problem is updating (aka, moving, and checking collisions) our instances. If you do the math you'll notice that if we have 100 instances being part of our population, and that we have around 50 tiles in our level, that means we're checking 5,000 times for collision each time we call our `update()` function, which is around 60 times per second when we're rendering (if you've gone through the settings file, you'll notice you can disable rendering, which means the algorithm runs much faster).

Now, turning our attention to the code, we'll be using python's threading module. Here's the code (I'll explain it in a bit):


        if settings.MODE == settings.Modes.concurrent:
            # divide players for threads
            chunks = np.array_split(groups.players_group, settings.SPLITS_N)
            threads = []

            for players in chunks:
                th = threading.Thread(target=update_players, args=(
                    players, groups.floor_tiles, settings.goal))
                threads.append(th)

            # start threads
            for th in threads:
                th.start()

            # join threads (wait for 'em to finish)
            for th in threads:
                th.join()


Here are the important points of that code:

1. That first `if` we're just checking how we should run our update method (remember you can change the mode in the settings file).
2. Then we're dividing our list of players in smaller chunks of equal size.
3. We create a thread per each chunk of players we had and we give it the function update (which is what we want it to execute), the list of floor tiles, and the goal, which are required objects in our update function.
4. We start those threads.
5. We call `join()` for each thread so we wait for each chunk to finish before we continue with the genetic algorithm.

If you run the project with the settings file using sequential mode, and then with concurrent mode, you'll notice that it runs even slower than the sequential mode, which is proof that it is not doing things at the same time (you can read about the GIL on python to learn more about why python can't run multiple threads at the same time).

Now, without further delay, let's attempt to improve performance with parallelism.