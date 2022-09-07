# The Evolution Sandbox and Constrained Evolution
a.k.a. The Ridiculous and Unnecessary efficiency of an irrefutably flawed simulation of the Indian Caste System

# PLEASE READ THIS

## Note to Readers

This is a simulation inspired by the caste system, as broadly understood to be the prevailing social structure in parts of the Indian subcontinent during at least the early-mid 20th century.

This very basic simulation makes uncountably many assumptions and is, by definition, not an accurate representation of reality.

**The results shown here should not be taken seriously by anyone.**

## A Brief Introduction to The Indian Caste System

The history of the caste system is very controversial and should be left to seasoned historians for debate.<br>
As it is broadly understood though, and at least in the early-mid 20th century in parts of India, it has been described to have the following characteristics:
* Society is divided into groups (`4` by _varna_ or `n` by _jati_ or other subdivision).
* Each group has an assigned profession.
* At birth, individuals are assigned the group of their parents. Individuals can:
  * Only work in the profession assigned to their group, and
  * Only reproduce with other members of their group.

The Caste System is a lot of other things too. <br>
The sum total of all the hate, discrimination and hopelessness suffered by the of victims of the Caste System over the ages cannot be quantified nor understood by anyone else.

It is the author's sincere and unwavering belief that the Caste System was and continues to be a terrible, terrible thing that enslaves people for life. It has no redeeming qualities whatsoever. Anyone who believes or tries to justify otherwise is categorically wrong and should seek professional help (and while they are at it, also register themselves on some kind of no-fly list for everyone's safety).

**Thank you for being on the same page.**

## Motivation: A Short Story

### How did it happen?

I have always wondered if the caste system:
* naturally came into existence as groups of migrants assimilated into Indian society over thousands of years, or
* was designed as a way to specialize society into four distinct branches in the hopes of creating some kind of super-society?

It is obviously the former. <br>
The mating habits of people cannot be monitored and/or enforced at the scale of a kingdom. Today. In the 21st century. <br>
It sure as grep cannot be done in a loosely-defined, always-at-war and ever-changing kingdom with tools and technology available in the nth millenium BC.

### But for the sake of science..

Lets assume that some all-powerful and universally-admired dynasty of rulers of a very stable kingdom was able to slowly and methodically influence multiple generations of their people by gently assimilating their orders into religious teachings and mythology. Lets assume that the great and learned dynasty founded by Queen Rani of the kingdom of City Nagar was on a mission to emulate their society along the lines of an ant colony or bee hive in the hopes of creating a super-society.

Queen Rani wondered <br>
If only she divided her population into 4 groups and built symbolic walls between them, surely those groups will adapt to their artificial niches through natural selection faster. Right? And they will eventually become much better at performing their role in society over time than the rest of the kingdoms with free and unrestricted societies. Right?

If you understand the science of evolution you intuitively know that the answer is

### Wait! Hold On. What?

Are you seriously saying that ancient Indians knew about evolution?

### YES

I am saying exactly that. <br>
Every ancient civilization understood evolution. Humans may have understood evolution even as hunter-gatherers. Some elderly primates may be able to individually figure it out too. I don't know if they do. I haven't asked them. But

You don't need to understand math, biology or any other modern science to understand how evolution works. <br>
Humans have been selectively breeding horses, canines, livestock and you-name-it for millenia. They have been talking about how much their babies look like each of the parents for millenia. They have been seeing their children grow up to have personalities that are derivatives of their own, always some from the father and some from the mother, for millenia.

Many, many people over the ages would have independently made the natural deduction that if qualities and traits are passed from one generation to the next, then there is a small part of every single one of their ancestors in them. That they had now passed those qualities and traits to their children. And that those qualities and traits could be thought of like this non-material and eternal thing that, unlike a human body that dies, has been passing from one body to the next through their entire lineage and will continue to do so for eternity. Some may have even written a book or two about it and given it some fancy-sounding name like an _aatma_ or something cool like that.

Yes, I am saying that the concept of evolution has been well understood by humans forever. <br>
What was so insightful about Darwin's work was that ALL life on Earth was the result of evolution and that YOU, Man who has been enslaving and riding horses for life, yes, YOU! YOU are distant cousins with each and every one of those horses. <br>
That was the revolutionary part. But

### I digress

So, Queen Rani of the eternally-stable kingdom of City Nagar, proud ruler of her fully-compliant people, is on a quest to create a super-society. She divides society into 4 groups representing the parts of a human body. Each of these groups will play a broadly defined role in society and together they will function as a super-organism.

Lets give the benevolent Queen Rani of the totally practical kingdom of City Nagar all the benefit of the doubt and assume that she was able to pull it off. <br>
Is she right? Did she create a super-society?

### Spoiler: She didn't

Well, the experiment clearly didn't work. I don't see any superhumans around. <br>
Which is a very, very long way to say that

**This is only a simulation. <br>
Human life and all its complexities cannot be simulated with a simple set of numbers and rules. <br>
We are not trying to do any of that here.**

**Our purpose is simple:** Follow our childish curiosity where it takes us and find out if in her very, very naive and theoretical understanding of the world, was Queen Rani's prediction correct? And more importantly, what else can we learn about how a society (or, more generally, any `population` of `individuals` with specialized labor that reproduces by passing traits to offspring) may change over time when artificial barriers are imposed on it. All while being very conscious about all of the very obviously flawed assumptions that we will make in our simple simulation. And continuously reminding ourselves not to take any of these results too seriously.

There is a lot of science to be done, so without further trying-very-hard-to-show-you-that-I-am-a-good-person-please-dont-send-me-death-threats-on-twitter, I give you

# The Evolution Sandbox

## Sandbox v0.1: Introduction to Genetic Algorithms

Our sandbox consists of a `World`. <br>
Everyone lives in the `World` and everything happens in the `World`.

* The `World` has a fixed population `N` at any given time.
* There is one `Assignment`(or task that an `Individual` can do).
* Each `Individual` is represented by a `Genome`, a real-valued number between `0` and `1`.
  * This number represents the `Fitness` (or productivity) of this `Individual` at doing the `Assignment`.
* The `Population` contains the entire set of `N` `Individual`s in the population, each represented by their own `Genome`.

> If an `Individual` represents a person in the sandbox, its `Genome` represents that person's genetic code, or DNA, that describes the person's traits and characteristics. These are the traits and characteristics they will pass to their offspring.
> 
> Note that actual human DNA contains 3 billion nucleotide pairs, and a person's "fitness" at a task can be a result of a hotpot of factors like nature, nurture, environment, motivation and possibly many other things science hasn't even discovered yet that are not passed between generations as traits and characteristics.
> 
> And  let's remind ourselves, once again, that this is only a simulation.<br>
> In our simulation, one number and that number alone represents an `Individual`'s `Fitness` at the `Assignment`.

Each `Individual` does the following during its lifetime:

1. Work
    1. Works on the `Assignment`,
    2. Is assigned a `Fitness`, equal to its productivity on the task.
2. Reproduction
    1. Makes itself available for reproduction with other `Individual`s,
    2. Reproduces zero or more times.
3. Retirement

> In the real world, people don't all reproduce zero or more times at random and all at once, and they don't immediately retire thereafter.
> In our sandbox, that's exactly what happens. Our `Individual`s work to their full potential at `Assignment`, then reproduce with potentially many other randomly picked partners, and die (or retire) immediately thereafter. They're less human and more salmon.

During Reproduction:
* Reproducing `Individual`s are chosen from the `Population` in pairs at random. Repetitions are allowed.
  * Those with higher `Fitness` have a higher chance of getting picked, but everyone gets a non-zero chance.
* `N` new `Individual`s are created.
* Each `Individual`'s `Genome` is a value between its parent's `Genome` values.
  * It can be any value between the two but there is a higher chance of it being closer to one of the two. This is called `Crossover`.
  * It also has a very small chance of changing into any value between `0` and `1`. This is called `Mutation`.

> There is no concept of a gender in the sandbox (it was written in San Francisco).
> In all seriousness though, there really is no value in representing gender in our sandbox in a population of fixed size `N`, where changing gender ratios do not matter.
> 
> There is no concept of marriage either. Anyone can reproduce with anyone else, and at random.

> Note that because only `N` new individuals are needed in a new `Generation` and they are picked randomly, some `Individual`s in the current generation may not be picked for reproduction at all, especially if they have low `Fitness`. Their traits and characteristics will simply cease to exist, and we press `F` to pay our respects.

> Both `Crossover` and `Mutation` are real-world processes that happen during sexual reproduction. The processes described above are very simplified versions of the actual way babies are made.

When Reproduction finishes:
* All `N` existing `Individual`s in the `Population` die.
* All `N` newly created `Individual`s become members of the `Population`.
* We call each set of `N` `Individual`s that are alive together at a time a `Generation`.

> It is important to understand that picking `Individual`s for reproduction based on their `Fitness`, and `Crossover` and `Mutation` between them to create a new `Generation` are all independent random process.
> * `Individual`s are chosen at random. It is even possible for the `Individual` with the lowest `Fitness` to be picked for reproduction all `N` times (but it is extremely unlikely).
> * The new `Genome` created from `Crossover` between two `Genome`s is a value chosen between its parents' values at random each time. Any value can be picked, often the same one as one of the parents. A new value, randomly picked, and with random chance, can replace this `Genome` through `Mutation`.
> 
> In other words,
> * Every `Genome` value in every`Individual` created through `Crossover` and `Mutation` between every pair of `Individual`s in every `Generation` during every `Iteration`.. Every single one of them has been created from a large no. of successive random processes.
> * The `Genome` values are not and can not be pre-determined to produce a particular result that we want to see. It is a truly random simulation.
> * The `Population` can look like any possible set of `Individual`s after any no. of `Iteration`s. Every single outcome has a nonzero chance of occurring in any `Generation`.

One sequence of Work on an `Assignment` followed by Reproduction with `Crossover` and `Mutation` of all `Individual`s in the `Population` is known as an `Iteration`.

The `Population` is said to Evolve as it changes with each successive `Iteration`.

## Simulation v0.1

Using shiny computer technology, we can simulate `Iteration` after `Iteration` on a `Population` as described above. Also
* We can look at the `Genome` of each `Individual` in the `Population`.
* We can look at how the `Genome` of the `Individual`s in each `Generation` changes.
* We can record how the `Population Fitness` (the average `Fitness` of `Individual`s in a `Population`) changes over the course of many hundreds of `Iteration`s.

And we will now do exactly these things.

### Initial Population
Let's start with a `Population` of `N = 10` `Individual`s.

The randomly initialized `Genome` or `Fitness` of each `Individual` is shown below.

### Iteration 01
We start with `Assignment`. Each `Individual` does its task with `Genome` productivity and is assigned the same value as its `Fitness`.

Let's now order the `Individual`s in decreasing order of their `Fitness`. `Individual`s higher on this list have a higher chance to reproduce than others.

Let's now simulate `Crossover` and `Mutation` between `N = 10` random pairs of `Individual`s from the `Population` with chances of getting picked as defined earlier.

We get the following new `Generation`, which becomes the new `Population`.

The `Iteration` is complete.

### Iteration 02
We follow all the above steps again on this new `Population`.

Here are the `Genome`s sorted by `Fitness`.

And the new `Generation` created from them.

### Iteration 03

> Those familiar with agent-based machine learning may identify the steps of `Crossover` and `Mutation` as exploitation and exploration respectively and see where this is going.