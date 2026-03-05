
# The Evolution Sandbox

The Evolution Sandbox is a framework for experimenting with long-term fitness optimization in populations featuring **specialization of labor**. It explores how genetic algorithms can reliably train highly-skilled "specialists" in environments where the nature and distribution of tasks vary over time.

---

## Problem Statement

### 1. Agentic AI

In Agentic AI, the goal is to develop models capable of executing interdependent actions on behalf of a user without step-by-step guidance. Agents must be self-directed and capable of performing tasks to a specific standard of satisfaction.

**Example: Travel Planning**

Travel planning is a high-dimensional constraint problem, which generic AI chatbots usually struggle with. There is no one-size-fits-all solution because "work" is defined by unique personas:

* **The Backpacker:** Prefers public transit and outdoor activities.
* **The Academic:** Focuses on museums and places of historical significance.
* **The Family:** Requires convenience and child-friendly curation.
* **The Retiree:** Prioritizes comfort and service.

Because individual/group preferences and global circumstances (visas, exchange rates) change over time, it is not enough for agents to merely adapt or specialize. They must keep evolving to meet unpredicted situational demands and changing patterns or needs of travel markets.

### 2. Long-term Autonomous Maintenance

Certain scenarios require autonomy that outlasts human civilizations or lifespans:

* **Nuclear Waste Guardianship:** Nuclear waste storage facilities like Onkalo in Finland must remain secure for tens of thousands of years. As human languages and records fail, we may need autonomous robots to monitor and maintain these sites.
* **Interstellar Exploration:** Voyages to other stars can take centuries. A self-sustaining robotic colony must be able to recycle parts and "evolve" new specialized roles to handle unforeseen deep-space scenarios.

### 3. Specialization in Biology (Animal Breeding)

Before the industrial revolution, horse breeding was the primary engine of specialization. Stables produced distinct lineages for travel, hauling, or battle. Today, we see this in working dogs (K9 units, service dogs, therapy dogs). The "demand" for these traits often shifts faster than natural selection, yet slower than digital iteration.

### A Common Pattern

These disparate fields share a common architecture:

1.  **Populations** consisting of individuals.
2.  **Specialization of labor** (distinct niches) among those individuals.
3.  **Dynamic Demand** for known and unknown specializations.
4.  **Sustained Adaptation** required over extreme timescales.

### The Role of Genetic Algorithms

Genetic algorithms (GAs) replicate natural selection to solve these problems. While GAs are typically used to find a single "optimal" solution, **The Evolution Sandbox** focuses on strategies for maintaining a diverse, specialized population that can pivot and serve a variety of dynamic roles to maximum efficiency as the environment shifts over long periods of time.

---

## Introduction to Genetic Algorithms (GAs)

Genetic Algorithms, in general, have the following common steps and properties which might be different between various experimental setups.

### Genotypes

In GAs, each individual in a population is defined by a **Genotype**, which resembles a sequence of genes in natural organisms. The genotype is represented as a list of numbers between 0 and 1 that each define the "level of activation" of the respective gene in that individual's genome.

### Phenotypes

Combinations of one or more gene(s) define an individual's capabilities and behavior, and therefore its performance on one or more tasks. This is the individual's **Phenotype**. The phenotype of an individual is not represented by numbers in GAs. Instead, it is implied from the individual's Genotype.

**Phenotypes in our examples:**
* For animals, the phenotypes are of the type: "size", "fur color", "friendliness", "predisposition to swim", etc. that together define their "breed".
* For Autonomous Robots, the phenotypes might be physical and behavioral characteristics of robots such as number of limbs, dimensions of limbs, centre of gravity, flexibility along each axis of rotation, propensity for risk-taking, etc.
* For Travel Agentic AI, the phenotypes might be characteristics about how it chooses flights, hotels, activities, etc.: "flights prioritizing budget or convenience", "distance of hotel from public transit", "vegan vs meat diet balance" or "daytime vs nighttime activities balance".

### Fitness

The measured or estimated performance of an individual on each task (based on its phenotype) is also a list of numbers between 0 and 1, each representing its **Fitness Score** on the respective tasks.

**Fitness scores in our examples:**
* For animals, it is their performance (measured or estimated) on their various possible real-world jobs.
* For robots, it is their performance (measured or estimated) on tasks like fire-fighting, fixing hull-breaches or nuclear fuel leaks, recycling components of robots, assembling new robots, maintaining the "master" computer, operating scientific equipment etc.
* For Travel Agentic AI, it might be the (measured or estimated) satisfaction of clients with the travel plans provided by that individual for each travel profile.

### Selection

Certain high-performance individuals from one generation must be selected to populate the next generation. In nature, selection occurs by individuals' capability of survival and in large part by chance. In GAs, selection is simply based on the individual's Fitness Score on the task(s) it was assigned in its lifetime.

> [!NOTE]
>
> A common misconception is that natural selection is solely about the **survival of the "fittest"** or the "strongest" individual(s) "winning" and passing on their genes. In both nature and in GAs, this is not true. Natural selection is instead the **survival of the "good enough"**.
> 
> If only the top 1% get to reproduce, the population quickly loses genetic diversity and becomes brittle. By allowing a wider "good enough" bracket to survive, the population maintains the diversity required to adapt to sudden environmental shifts or new types of tasks.

### Reproduction

In GAs, like in nature, individuals in a population pass their traits to the next generation by creating new individuals through **Reproduction**. They then "die" and are replaced by the next generation. This mimics the natural world, but unlike in the natural world the entire generation is replaced by the next one all at once in GAs. This makes it simpler to track changes in fitness generation-by-generation.

Note that in some GA setups, it is also possible for certain high-fitness individuals to be kept "alive" in the next generation as survivors.

### Crossover and Mutation

Reproduction has two aspects to it.

During **Crossover**, pairs of individuals selected for reproduction produce an offspring whose genome contains the same number of genes as its parents, and each gene of the offspring is a combination of the respective gene in the parents. In nature, one out of the two parents' genes is selected and passed on to the offspring for each gene in the species' genome. In GAs, individuals can crossover with others or with themselves, and each of the resulting genes (values) can be a selected value from one of the parents, or a formulaic combination of the respective values of the parents.

In addition, **Mutation** is a change to one or more genes of the offsrping that happens completely at random during reproduction. In nature, this can be a random change to the gene's chemical structure. In GAs, a gene's value can be randomly nudged during mutation or completely replaced by a new random value between 0 and 1.

### Iterations

In GAs, the following constitute the passing of one generation and the creation of the next generation:

* Assignment of tasks to individuals based on their measured or estimated fitness scores,
* Evaluation of individuals in the current generation on their assigned tasks,
* Selection of the most "fit" individuals from among the population,
* Reproduction by those individuals through Crossover and Mutation to create a new generation,
* Replacement of the old generation with the new one.

This is one iteration in a GA.

### Evolution

In each iteration (each new generation), selection ensures that "more fit" individuals (as per their performance on assigned tasks) have a higher chance to pass on their genes while "less fit" individuals have a lower chance to do so. Over time, more and more of the desirable genes (for the set of required tasks at that time) stay and propagate in the population's individuals.

This is Evolution.

---

## Experimental Setup

The **Evolution Sandbox** is setup in the following way.

### Goal

The primary goal of the sandbox is to evaluate various strategies of partitioning and controlling reproduction cycles of a population to optimize for maximum overall population fitness on multiple specialized tasks over hundreds to thousands of iterations, given a fixed set of underlying rules for task assignment, selection and reproduction.

The following are non-goals:
* Creating an accurate simulation of real-world scenarios.
* Evaluating strategies for assignment of tasks to individuals.
* Evaluating strategies for selection or survival of individuals.
* Evaluating strategies for crossover or mutation during reproduction.
* Optimizing hyperparameters of the underlying assignment, selection, crossover or mutation techniques.

It is therefore a higher-level optimization framework than what genetic algorithm libraries usually provide.

> [!NOTE]
>
> The Evolution Sandbox Library does make all the configuration required for the above non-goal optimizations available to you in a single easy-to-read configuration file. However, the evaluation, visualization and optimization tools in this library are only designed for comparing higher-level strategies given a fixed set of rules for the underlying genetic algorithm.
>
> Feel free to add your own tools for lower-level optimizations if you wish to experiment with them.

### The Genetic Algorithm

The underlying genetic algorithm in the Evolution Sandbox is setup with the following parameters:

#### Population Parameters

* Population Size: `N`, with individuals (`i`) numbered `1` to `N`.
* Genome Size: `G`, with genes (`g`) numbered `1` to `G`.
* No. of tasks: `T`, with tasks (`t`) numbered `1` to `T`.

Additionally, we represent:
* `v(i, g)` as the value of gene `g` for individual `i`, between `0` and `1`.
* `f(i, t)` as the fitness of individual `i` on task `t`, between `0` and `1`.

#### Simplification of parameters

Since we are not trying to optimize the underlying genetic algorithm, we can make some simplifications to make the higher-level simulation run faster and for more iterations:

**Simplification of Population Distribution**

We assume that:

* `N` % `T` = 0, or in other words, the population can be split into as many groups of equal size as there are tasks.

This makes it easy to track the performance of the population on individual tasks with the same number of individuals performing the same task.

> [!NOTE]
>
> This does not mean that there will always be the same number of individuals required for or assigned to each task. It simply means that, if necessary, it is possible to split the population into smaller groups of equal size.

**Simplification of Individual Performance**

We assume that:

* There are as many tasks as there are genes in the population's genome. In other words, `G` = `T`.
* The value of each gene of an individual independently and directly represents the individual's fitness in performing the respective task. In other words, `v(i, g) = f(i, t)`

As a result of this simplification, the genotype of an individual directly translates to the combined impact of its phenotype on the performance of the corresponding tasks.

> [!NOTE]
>
> It may seem like a gross oversimplification, but it does not impact the quantitative analysis of higher-level strategies. This is because fitness on a task is a function of the traits in the phenotype, each of which is a function of the genes in the genotype. We are simply replacing both of these mappings with identity functions. In other words, we are directly simulating the fitness instead of the constituent phenotypes and genotypes that produce that fitness.
>
> Simulating each of these individually only complicates our computations without adding value to the higher-level comparison we want to do on our evolution strategies.

### Iteration Specifics

#### Task Priorities

Tasks have priorities.

The priority of each task `t` is represented as: `p(t)`, which is between `1` and `T`.

Tasks are filled greedily and in order of priority by the best available individuals for each task.

Note that this means that only the task with the highest priority is guaranteed to get the most qualified individuals assigned to it. An individual who might have the highest fitness for task priority 2 might be assigned to task priority 1 if it is among the individuals with the highest fitness for task priority 1.

The lowest priority task always gets the leftover individuals assigned to it after all other `T - 1` tasks have been assigned.

#### Assignment

When individual `i` is assigned to task `t`, we represent it as: `a(i) = t`.

An individual's fitness score is therefore `v(i, a(i))`.

#### Selection

Selection occurs based on fitness score of individuals on their assigned tasks.

Individuals are sorted by their fitness scores, and then `N` pairs of individuals are picked from this sorted list to create the next generation.

The chance of selection is based on a PDF with parameters: `beta(1, B)`, giving individuals with higher fitness scores a higher chance of selection.

#### Reproduction

Once individual pairs have been selected, each of the `N` pairs produces one individual for the next generation.

**Crossover**

During crossover, each value for each gene for the new individual `v(i, g)` is picked from all values between the respective values of the same genes in it's parents (`v(p1, g)` and `v(p2, g)`), with probability defined by a PDF with parameters: `beta(B, B)`.

This gives a high chance for the new value to be the same as one of the parents' values while also allowing for "nudge" style mutations that shift the value slightly towards the other parent. This also slightly compensates for the Simplification of Individual Performance we made earlier by simulating some of the complexity of genotype to phenotype to fitness score mappings.

**Mutation**

With probability `M`, each gene value, after it is picked from crossover, can be replaced by a completely random number picked uniformly between `0` an `1`.

> [!NOTE]
>
> Note that for simplicity, only two parameters control all randomness in the selection and reproduction steps:
> * `B >= 1` controls selection and crossover.
> * `0 < M < 1` controls mutation.

#### Iterations

The creation of a new generation marks the end of the previous iteration and the beginning of the next iteration. At the end of each iteration, we record:

* **Population fitness:** The average fitness across all individuals in the population.
* **Task fitness:** For each task `t`, the average fitness for all individuals that were assigned task `t`.

### Putting it all together

Below is a typical population with `N = 40` individuals and `T = 4` tasks, allowing `10` individuals to be assigned to each task.

<details><summary> About this Figure </summary><br>

  * On the horizontal axis are individuals. There is one column for each individual in the population.
  * On the vertical axis are genes (or tasks corresponding to each gene). There is one row for each gene / task.

  > * Tasks are ordered by priority on the vertical axis, i.e., `p(1) = 1, p(2) = 2, p(3) = 3, p(4) = 4`
  > * Each individual `i` is represented by a vertical slice of 4 genes with each value corresponding to `v(i, g)` or `f(i, t)`.
  > * The scale on the right shows the color assigned to the gene values. Brighter colors represent higher activation for the gene (or higher fitness for the corresponding task) closer to `1`. Dimmer colors represent lower values closer to `0`.
  > * The task assigned to each individual (`a(i)`) is shown as a red bounding box around the individual's respective gene for that task.
</details>

<details><summary> View Figure </summary><br>
  <img src="images/population/intro/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
</details>

#### Observations

* The overall population fitness is `0.75`.
* The task with highest priority (`t = 1`) has the most competent individuals greedily assigned to it.
* As a result of priority-based greedy assignment, some individuals may not be assigned to their strongest task:
  * Individual `i = 18` is assigned task `1` (`a(18) = 1`) even though its strongest gene is for `t = 2`.
  * Individual `i = 33` is assigned task `1` (`a(33) = 1`), even though its strongest task is the lowest priority task `t = 4`.
* The fitness scores for individuals like `i = 18` and `i = 33` above `v(18, 1)` and `v(33, 1)` respectively, instead of that of their strongest task.
  * As a result of this, they will have a lower chance of survival in the next generation.

### Why Greedy Assignment based on Priorities?

It may seem like a suboptimal choice to use greedy assignment for tasks based on priorities, but it is the most accurate representation of real-world scenarios.

* **Animal Breeding**: Different "jobs" for horses, dogs, etc. fetch different prices for the breeders. For example, racing horses will always fetch the highest prices and it is in the best interst of the stables to assign the best possible horses for that role to stay competitive.
* **Autonomous Robots**: Tasks that involve survival will always be higher priority:
  * In the case of nuclear waste management, fixing fuel leaks or fighting fires.
  * In the case of interstellar travel, fixing hull breaches or damaged radiation shielding.
* **Agentic AI**, recent retirees are the largest, highest spending and most picky group of travelers, whereas college-age backpackers are the lowest spending and least picky. A travel platform would prioritize the satisfaction of the former group vs the latter to maximize profit.

While we will briefly experiment with other assignment strategies later, greedy priority-based assignment works best for the purpose of our simulation.

---
