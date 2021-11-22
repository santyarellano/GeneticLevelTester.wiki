After trying to optimize performance with concurrency (and failing), I decided to give it a try with parallelism, and just to avoid the intrigue, it worked.

First of all, let me explain again what the purpose of parallelism is in as few words as possible... TO DO MULTIPLE THINGS AT THE SAME TIME!

Yeah, as simple as that, if you want the long explanation, please go to the concurrency part of this documentation as I explained it better there.

Having said that, let's go back to how we should optimize this algorithm. As we know, the algorithm spends a lot of time in the `update()` section of the "game", as it needs to check a bunch of things for every single instance in our population, so it would be really nice to distribute that task along many processes. Luckily it was possible with the help of python's `multiprocessing` module, which looks quite similar to how the `multithreading` module looks, which is something like this:

        # divide players for processes
        splits = np.array_split(groups.players_group, settings.SPLITS_N)

        # create processes
        processes = []
        for players_chunk in splits:
            # create process
            pr = mp.Process(target=chunk_lifetime, args=(players_chunk, groups.floor_tiles, settings.goal, settings.SCR_W, settings.SCR_H, settings.ret_players))
            processes.append(pr)

        # start processes
        for pr in processes:
            pr.start()

        # join processes (wait for 'em to finish)
        for pr in processes:
            pr.join()
        
        groups.players_group = list(settings.ret_players)
        settings.ret_players[:] = []


First, we need to split our players group like we did with concurrency, this way we can pass on a smaller chunk of players to our processes.

Then, we need to create our processes. However, as you may have noticed, there are some weird things on that line: the first one is... what is that `chunk_lifetime` function we're calling in our new process? Weren't we going to call update? Well... I noticed that if we created new processes every time we needed to update our players, we spent a lot of time creating the processes, and the advantage of parallelism got lost, so I took a different approach, we are going to run the whole lifetime of our population. You read it right, the whole lifetime, we create them, then we distribute them in processes, we update them until they finish their instructions or they die, and we collect their brains in the end to create the new and improved babies.

The second thing you might have noticed is that `ret_players` parameter we're passing to our function. That was a hacky way (I believe there could've been a better way) to fix an issue with retrieving the brains of our players. Somehow, instead of passing the values by reference, like Python always does, it seems that when we create new processes Python creates copies of our data and our players go on and live in the matrix for the rest of their lives, and we end up knowing nothing about them in the end. To fix that we use a handy tool  called `Manager` which comes from the multiprocessing module, and with that we create a new list called `ret_players`. The difference with this new list and the usual lists we use in python is that this list created with the Manager module has some shared-memory capabilities, which we need in order to retrieve information of our players after they die in their alternate reality.

To create such list we only need this 2 lines:

    settings.mem_manager = mp.Manager()
    settings.ret_players = settings.mem_manager.list() # shared memory list to use in processes

We put these lines in out main file when we're setting up our whole algorithm so we can reuse that list and avoid spending time creating it each time we need to go through the lifetime of our players. And the rest of the code is just the same as the one in concurrency: we start our processes, we call `join()` so the main process waits for them to finish, and we retrieve the players from the shared-memory list.

And there you have it! That's how we implemented parallelism in our genetic algorithm!

Yet... if you run it you will notice that it runs even slower than the sequential approach. The thing is, we were using a very small size of population. So small that the time we spent splitting the population and creating the processes took more time than actually running the whole lifetime of our instances. To fix that we just need to increase A LOT the size of our population (let's say to 7,000 instances), which could be useful for large levels. And if you run it and compare it with the sequential approach, you should see that the parallel approach is much faster. Anyway, I'll leave a screenshot of the comparation (remember that it depends on how many cores your cpu has and how fast it is).

![screenshot of time comparation](https://github.com/santyarellano/GeneticLevelTester/blob/master/wiki_src/parallelism_ss.png)


Parallelism works and it is faster! Yay!