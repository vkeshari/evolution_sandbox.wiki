
> [!TIP]
>
> For an introduction to Genetic Algorithms and details about experimental setup in the Evolution Sandbox, head over to [[the overview | The Evolution Sandbox]].
>
> **It is recommended to read this introduction to understand some of the nuances and choices made in this report.**

> [!IMPORTANT]
>
> For consistency, all experiments in this report will use the following hyper-parameters for the underlying Genetic Algorithm:
> 
> * `B = 2.5`
> * `M = 0.01`

# The Need for Optimization

## Population Representation

Below is a typical population with `N = 40` individuals and `T = 4` tasks, with `10` individuals assigned to each task.

> It is recommended to familiarize yourself with this representation as we will see it frequently in the following sections.

> Note that this is the same representation that was introduced in the "Example Population" section of the overview wiki.

<details><summary> About this Figure </summary><br>

  * On the horizontal axis are individuals. There is one column for each individual in the population.
  * On the vertical axis are genes (or tasks corresponding to each gene). There is one row for each gene / task.

  > * Each individual `i` is represented by a vertical slice of 4 genes with each value corresponding to `v(i, g)` or `f(i, t)`.
  > * The scale on the right shows the color assigned to the gene values. Brighter colors represent higher activation for the gene (or higher fitness scores for the corresponding task) closer to `1`. Dimmer colors represent lower values closer to `0`.
  > * The task assigned to each individual (`a(i)`) is shown as a red bounding box around the individual's respective gene for that task.
  > * If tasks have priorities, they are ordered by priority on the vertical axis, i.e., `p(1) = 1, p(2) = 2, p(3) = 3`, and so on, with `1` as the highest priority.
  > * Parameters **Evolution Strategy**, **Random Assignment Priorities** and **Random Assignment Sizes** will be introduced in later sections.
</details>

<details><summary> View Figure </summary><br>
  <img src="images/population/intro/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
</details>

> [!TIP]
> Collapse figures after you are done with them for improved readability. There are 50+ graphs in this report and they will clutter the page if left opened.

## Single-task Evolution

In the case of a single task, assignment is trivial: All individuals are assigned the same one task. Below is the result of evolution.

**Population Parameters:**

> * `N = 40`
> * `T = 1`

### Results

<details><summary> Single-task Evolution </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/singletask/NO_RESTRICTIONS_False_False_p40_a1_g1_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/singletask/NO_RESTRICTIONS_False_False_p40_a1_g1_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/singletask/NO_RESTRICTIONS_False_False_p40_a1_g1_i100.png" width = "100%">
    </details>
</details>

### Observations

As expected:

* The most fit genes are selected in each generation,
* "Better" genes appear periodically due to mutation and are selected with higher priority, and
* The overall Population Fitness increases over time:
  * `F(0) = 0.49`
  * `F(10) = 0.91`
  * `F(100) = 0.97`

## Multi-task Evolution

With multiple tasks, a strategy for task assignment is needed. Three assignment strategies are explored below, along with their results on evolution.

**Population Parameters:**

> * `N = 40`
> * `T = 4`

### Random Assignment

For the baseline result, tasks are assigned at random.

> * `ASSIGNMENT_STRATEGY = RANDOM`

#### Results

<details><summary> Multi-task Evolution with Random Assignment </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/assignmentcompare/random/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/assignmentcompare/random/NO_RESTRICTIONS_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/assignmentcompare/random/NO_RESTRICTIONS_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

#### Observations

Similar to single-task optimization:

* The most fit genes are selected in each generation,
* "Better" genes appear periodically due to mutation and are selected with higher priority, and
* The overall Population Fitness increases over time:
  * `F(0) = 0.52`
  * `F(10) = 0.70`
  * `F(100) = 0.72`
* However, `F` does not show as much improvement after `100` iterations as seen in the single-task example.

### Greedy Priority-based Assignment

Tasks have priorities and are assigned in order of priority with the best available individuals.

> * `ASSIGNMENT_STRATEGY = ASSIGNMENT_PRIORITY`

#### Results

<details><summary> Multi-task Evolution with Greedy Priority-based Assignment </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/assignmentcompare/priority/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/assignmentcompare/priority/NO_RESTRICTIONS_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/assignmentcompare/priority/NO_RESTRICTIONS_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

#### Observations

* In a counter-intuitive result, the overall Population Fitness decreases over time:
  * `F(0) = 0.69`
  * `F(10) = 0.66`
  * `F(100) = 0.60`
  * Longer term, the overall Population Fitness plateaus at around `F(100+) = 0.60`.

> **What happened?**
>
> * Because higher-priority tasks get the best available individuals, the fitness score of each individual is not the "best" gene in its genome, but the value of the gene corresponding to the task assigned to it.
> * If a task (regardless of priority) has individuals with the highest fitness scores, evolution will optimize for that task until a mutation creates an individual with an even higher priority that is assigned to another task.
> * Evolution will therefore keep optimizing for one task at a time forever.

> Greedy Priority-based Assignment is the best representation of the real world, and we want it to produce results that are not only better than random assignment, but also close to or at-par with the results seen in single-task evolution.

### Assignment Matching

For completeness, let us also look at a third assignment strategy that models individuals and assignments as a **Stable Marriage Problem**, with assignment requirements prioritized over individuals' choices.

> * `ASSIGNMENT_STRATEGY = ASSIGNMENT_MATCHING`

#### Results

<details><summary> Multi-task Evolution with Assignment Matching </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/assignmentcompare/matching/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/assignmentcompare/matching/NO_RESTRICTIONS_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/assignmentcompare/matching/NO_RESTRICTIONS_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

#### Observations

* Once again, the overall Population Fitness decreases over time:
  * `F(0) = 0.82`
  * `F(10) = 0.69`
  * `F(100) = 0.62`
  * Longer term, the overall Population Fitness again plateaus at around `F(100+) = 0.60`.

**The same limitation**

The same issue as with Greedy Priority-based Assignment is observed: The task with the "best" individuals assigned to it gets optimized for while other tasks have to settle for genes coding for the unused genes of those individuals.

> This shows that using a more sophisticated matching algorithm for task assignment does not improve the decreasing Population Fitness trend seen in priority-based greedy task assignment.

### Inference

Both non-random assignment strategies explored above cause Population Fitness to decrease over time due to excessive local optimization on a single task at the expense of others.

**This is why we must optimize multi-task evolution with higher-level strategies.**

---

# High-level Strategies for Multi-task Optimization

For consistency, the same population parameters are used in this section as before.
 
**Population Parameters:**

> * `N = 40`
> * `T = 4`

**Evolution Parameters:**

> * `ASSIGNMENT_STRATEGY = ASSIGNMENT_PRIORITY`

## No Restrictions

For the baseline result, no restrictions are applied to the population.

> * `EVOLUTION_STRATEGY = NO_RESTRICTIONS`

The below results are similar to those in the Greedy Priority-based Assignment sub-section above, but the evolution run is repeated here for quick reference and comparison with other evolution strategies.

### Results

<details><summary> Multi-task Evolution with No Restrictions </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/evolutioncompare/basic/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/evolutioncompare/basic/NO_RESTRICTIONS_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/evolutioncompare/basic/NO_RESTRICTIONS_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

### Observations

* The overall Population Fitness decreases over time, as seen earlier:
  * `F(0) = 0.78`
  * `F(10) = 0.69`
  * `F(100) = 0.65`
  * The overall Population Fitness plateaus at around `F(100+) = 0.60`.

## Artificial Niches

A common approach to fitness optimization in GAs is to partition the population into as many groups as there are tasks.

Groups are numbered `1` to `T`.

**Population Restrictions**

Individuals whose group `r(i)` is `r(i) = t`:

* Can only be assigned to the corresponding task `t`
* Can only reproduce with other individuals `i'` with group assignment `r(i') = t`

> * `EVOLUTION_STRATEGY = ALL_RESTRICTIONS`

In this way, individuals in group `r` can optimize their fitness scores for the specific task `r` in isolation.

> This is how natural evolution works, e.g., in the widely studied case of finches on the Galapagos Islands. The natural division of individuals into groups lets them optimize for survival in their respective niches.
>
> Similarly, in animal breeding, individuals are split into groups so that each group can optimize for their assigned tasks. This is what eventually leads to the emergence of "breeds" of dogs or horses.

### Results

<details><summary> Multi-task Evolution with Artificial Niches </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/evolutioncompare/basic/ALL_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/evolutioncompare/basic/ALL_RESTRICTIONS_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/evolutioncompare/basic/ALL_RESTRICTIONS_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

### Observations

* Here, groups are ordered left-to-right by the task each group's individuals are restricted to, i.e., if `r(i) = t`, then `a(i) = t`
  * This essentially creates four independent single-task evolution niches.
* As expected, the overall Population Fitness increases over time:
  * `F(0) = 0.45`
  * `F(10) = 0.92`
  * `F(100) = 0.95`
  * The overall Population Fitness plateaus at around `F(100+) = 0.96`.

## Excessive Restrictions

When a population is split into groups or artificial niches, two restrictions are placed on individuals:

* An individual can only be assigned the task corresponding to its group
* An individual can only reproduce with other individuals in its group

Let's ask the following question:

**What happens if only one of these restrictions at a time is placed on individuals?**

The following new strategies appear:

* The population is split into groups and reproduction is restricted to individuals within the same group, but there is no restriction on task assignments.
* The population is not split into groups, but reproduction is restricted to individuals with the same assigned task.

Let us now look at results with these new evolution strategies.

> Intuitively, it appears that both of these evolution strategies will produce results that are somewhere in-between the `NO_RESTRICTIONS` and `ALL_RESTRICTIONS` strategies.

## Crossover by Group Only

**Population Restrictions**

The excessive restrictions of Artificial Niches are relaxed as follows.

* No restriction is placed on assignment, i.e. any individual can be assigned any task, but
* An individual with group assignment `r(i) = t` can only reproduce with other individuals `i'` with group assignment `r(i') = t`.

> `EVOLUTION_STRATEGY = CROSSOVER_BY_GROUP_ONLY`

### Results

<details><summary> Multi-task Evolution with Group-Crossover </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/evolutioncompare/basic/CROSSOVER_BY_GROUP_ONLY_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/evolutioncompare/basic/CROSSOVER_BY_GROUP_ONLY_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/evolutioncompare/basic/CROSSOVER_BY_GROUP_ONLY_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

### Observations

* The overall Population Fitness shows better results compared to strategy `ALL_RESTRICTIONS`:
  * `F(0) = 0.72`
  * `F(10) = 0.85`
  * `F(100) = 0.93`
  * The overall Population Fitness plateaus at around `F(100+) = 0.98`.
* While the overall Population Fitness achieves a higher value long-term, it is noted that it takes relatively more iterations to get to the same value as strategy `ALL_RESTRICTIONS`.

* It can also be seen that individuals in each group have implicitly developed a specialization in one of the tasks.

> **This is a surprising result.**
>
> Not only has reducing restrictions on the population produced better (albeit slower) results, the groups have developed similar task specializations as if both restrictions were enforced.

> Given the above result, it would be reasonable to expect that the other strategy with reduced restrictions would produce worse results than both `ALL_RESTRICTIONS` and `CROSSOVER_BY_GROUP_ONLY`, so that a combination of the two less-restrictive strategies produces the observed "middle" results in `ALL_RESTRICTIONS`.

## Crossover by Assignment Only

**Population Restrictions**

The excessive restrictions of Artificial Niches are relaxed as follows.

* No restriction is placed on assignment, i.e. any individual can be assigned any task, but
* An individual with task assignment `a(i) = t` can only reproduce with other individuals `i'` with the task assignment `a(i') = t`.
  * In practice, groups of individuals are dynamically created based on their assignments in each generation and reproduction is then restricted to within those groups as above.

> `EVOLUTION_STRATEGY = CROSSOVER_BY_ASSIGNMENT_ONLY`

### Results

<details><summary> Multi-task Evolution with Assignment-Crossover </summary><br>

  * <details><summary> Generation: 0 </summary><br>
      <img src="images/population/evolutioncompare/basic/CROSSOVER_BY_ASSIGNMENT_ONLY_False_False_p40_a4_g4_i0.png" width = "100%">
    </details>
  * <details><summary> Generation: 10 </summary><br>
      <img src="images/population/evolutioncompare/basic/CROSSOVER_BY_ASSIGNMENT_ONLY_False_False_p40_a4_g4_i10.png" width = "100%">
    </details>
  * <details><summary> Generation: 100 </summary><br>
      <img src="images/population/evolutioncompare/basic/CROSSOVER_BY_ASSIGNMENT_ONLY_False_False_p40_a4_g4_i100.png" width = "100%">
    </details>
</details>

### Observations

* Once again, the overall Population Fitness shows better results compared to strategy `ALL_RESTRICTIONS`:
  * `F(0) = 0.70`
  * `F(10) = 0.91`
  * `F(100) = 0.95`
  * The overall Population Fitness plateaus at around `F(100+) = 0.97`.
* Note that the groups shown in these graphs are created dynamically in each generation based on individuals' assignments. They disappear when the population is replaced by the next generation.

> **This is another surprising result.**
>
> Not only does this strategy produce the same results and in a similar number of iterations as `ALL_RESTRICTIONS`, it also outperforms it long-term similar to `CROSSOVER_BY_GROUP_ONLY`.

## Inference

It can be inferred from these results that the evolution strategy `ALL_RESTRICTIONS` is not only overly restrictive, but it is also suboptimal compared to both of the less-restrictive strategies introduced above.

By relaxing restrictions, the population maintains some form of "latent diversity" that rigid niches lack, enabling individuals to pivot between tasks more effectively as the population evolves.

**In other words, creation of artificial niches is not an optimal solution to the multi-task fitness optimization problem.**

---

# Long-Term Comparison of Evolution Strategies

In the above experiments, population size, number of tasks and number of iterations were all kept small to visually demonstrate differences in evolution strategies. Now, these evolution strategies can be compared on larger populations, more tasks and for many more iterations.

In this section, the following parameters are used in each simulation:
 
**Population Parameters:**

> * `N = 200`
> * `T = 10`

**Evolution Parameters:**

> * `ASSIGNMENT_STRATEGY = ASSIGNMENT_PRIORITY`
> * Number of iterations: `1000`
> * Number of iterations shown: `500`

**Aggregation Parameters**

> * Number of simulation runs = `100`
> * `FITNESS_AGGREGATION_TYPE = AVERAGE`
> * `TIME_AGGREGATION_TYPE = MEDIAN`

## Fitness Optimization Representation

Below is the result of running evolution `100` times for `1000` iterations on a population with `N = 200` individuals and `T = 10` tasks, with `20` individuals assigned to each task. All four evolution strategies are shown together for comparison of Population Fitness over time.

> It is recommended to familiarize yourself with this representation as we will see it frequently in the following sections.

<details><summary> About this Figure </summary><br>

  * The simulation is run `100` times and the results shown here are aggregated over those runs.

  * On the horizontal axis are iterations.
    * While only `500` iterations are shown for ease of visualization, the simulation is run for a total of `1000` iterations.
  
  * The vertical axis is split into two graphs.
    * The upper graph shows overall Population Fitness (`F`) after each iteration.
      * **Aggregation:** The `F` values after each iteration are averaged over `100` simulation runs.
    * The lower graph shows the number of iterations it takes for each evolution strategy to first reach overall Population Fitness values `F = 0.80`, `F = 0.90` and `F = 0.95`.
      * **Aggregation:** The number of iterations is the median value among `100` simulation runs.

  > * The "key" `EvolutionStrategy` indicates that the four lines in the upper graph and four bars in the lower graph are for different evolution strategies, as shown in the legend.
  > * Parameters **Random Assignment Priorities** and **Random Assignment Sizes** will be introduced in the coming sections.

</details>

<details><summary> View Figure </summary><br>
  <img src="images/fitness/randomness/NOFIT_BYSTRATEGY_VAR_False_False_p200_a10_g10_i1000_r100.png" width = "100%">
</details>

### Observations

As seen earlier:
* `NO_RESTRICTIONS` produces the worst results, reaching a high of `F = ~0.70` and continuing to decline from there.
* `ALL_RESTRICTIONS` produces much better results, with `F = 0.97` after `1000` iterations.
  * It takes `9` iterations to reach `F = 0.90` and `113` iterations to reach `F = 0.95`.
* `CROSSOVER_BY_GROUP_ONLY` optimizes slower than `ALL_RESTRICTIONS`, but reaches a higher `F = 0.98` after `1000` iterations.
  * It takes `48` iterations to reach `F = 0.90` and `165` iterations to reach `F = 0.95`.
* `CROSSOVER_BY_ASSIGNMENT_ONLY` produces the best results:
  * It optimizes the fastest among all strategies, reaching `F = 0.95` in only `3` iterations.
  * After `1000` iterations, it reaches `F = 0.99`, the highest value among all four strategies.

## Task Randomization

So far, tasks have had equal sizes and consistent priorities throughout the simulation.

> In the above example, each task has a constant `20` spots available to fill and its priority remains the same throughout the simulation.

Now, the effect of task randomization can be evaluated.

There are two types of task randomization:

* **Random Priorities:** Assignment priorities change over time.
* **Random Sizes:** The number of individuals assigned to each task changes over time.

To test the resilience of the Evolution Strategies introduced above, task priorities and sizes will be randomized for every new generation.

## Random Task Priorities

In every new generation, the priorities of tasks is shuffled.

> * `RANDOMIZE_ASSIGNMENT_PRIORITIES = True`

### Results

<details><summary> View Figure </summary><br>
  <img src="images/fitness/randomness/NOFIT_BYSTRATEGY_VAR_True_False_p200_a10_g10_i1000_r100.png" width = "100%">
</details>

### Observations

There is very little change in performance compared to no task randomization.
* `CROSSOVER_BY_ASSIGNMENT_ONLY` performs best.
* Both `ALL_RESTRICTIONS` and `CROSSOVER_BY_GROUP_ONLY` are close behind, but the former continues to be faster to optimize.
* `NO_RESTRICTIONS` notably performs worse than before.
* It should be noted that all three non-trivial strategies take slightly longer to get to `F = 0.95` than before.

Therefore, all three non-trivial evolution strategies are resilient to task priority prioritization.

## Random Task Sizes

In every new generation, the number of individuals required for each task is randomized to be between `0.5x` to `2x` of the default.

> * Without randomization, each task has `N / T` available slots to fill.
> * With randomization, each task has between `N / 2T` and `2N / T` available slots. The sum of all available slots continues to be `N`, so that there continue to be as many task slots as there are individuals.

> `RANDOMIZE_ASSIGNMENT_SIZES = True`

### Results

<details><summary> View Figure </summary><br>
  <img src="images/fitness/randomness/NOFIT_BYSTRATEGY_VAR_False_True_p200_a10_g10_i1000_r100.png" width = "100%">
</details>

### Observations

There is a big difference in performance for all non-trivial evolution strategies.
* `NO_RESTRICTIONS` is notably unaffected by this randomization.
* All other evolution strategies see large drops in long-term Population Fitness:
  * `ALL_RESTRICTIONS` drops to `F = 0.82`.
  * `CROSSOVER_BY_ASSIGNMENT_ONLY` drops to `F = 0.86`.
  * `CROSSOVER_BY_GROUP_ONLY` drops to `F = 0.90`.
* Similarly all other evolution strategies also take longer to first get to `F = 0.90`, and none of them ever reach `F = 0.95`.
  * `CROSSOVER_BY_ASSIGNMENT_ONLY` continues to optimize the fastest.
  * `CROSSOVER_BY_GROUP_ONLY` now optimizes faster than `ALL_RESTRICTIONS`, and reaches the highest long-term Population Fitness too.

Therefore, randomizing task sizes has a big effect not only on the long-term Population Fitness of all non-trivial evolution strategies, with no strategy exceeding `F = 0.90`, but also changes the ordering of strategies so that `CROSSOVER_BY_GROUP_ONLY` produces the best results long-term.

## Both Task Randomizations Together

In every new generation, tasks priorites are shuffled and their available slots randomized as described above.

> * `RANDOMIZE_ASSIGNMENT_PRIORITIES = True`
> * `RANDOMIZE_ASSIGNMENT_SIZES = True`

### Results

<details><summary> View Figure </summary><br>
  <img src="images/fitness/randomness/NOFIT_BYSTRATEGY_VAR_True_True_p200_a10_g10_i1000_r100.png" width = "100%">
</details>

### Observations

As expected, there is a drop in performance for all evolution strategies.
* `NO_RESTRICTIONS` shows a similar drop as in the case where only task priorities were randomized.
* `ALL_RESTRICTIONS` shows a similar drop as in the case where only task sizes were randomized.

> Together, these evolution strategies show the following resilience properties:
>
> * `NO_RESTRICTIONS` is resilient to changes in task sizes.
>   * This is expected as there is no partitioning of the population.
> * `ALL_RESTRICTIONS` is resilient to changes in task priorities.
>   * This is also expected, as the individuals in each group are isolated into niches and can only work on the task assigned to their group, making priorities redundant.

The more interesting results are seen in the less-restrictive evolution strategies introduced in this report:
* `CROSSOVER_BY_ASSIGNMENT_ONLY` shows a further drop in performance, matching that of `ALL_RESTRICTIONS` long-term. However, it continues to be the fastest to initial optimization (up to iteration ~5).
* `CROSSOVER_BY_GROUP_ONLY` emerges as the most resilient strategy, outperforming all others in long-term optimization. It is only outperformed by `CROSSOVER_BY_ASSIGNMENT_ONLY` in initial optimization speed.

## A Closer Look

A closer look at only the first 100 iterations of the same experiments as above shows the differences between various evolution strategies in the initial phase of optimization.

<details><summary> Evolution Strategies by Task Randomization </summary><br>

  * <details><summary> No Randomization </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYSTRATEGY_VAR_False_False_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYSTRATEGY_VAR_True_False_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
  * <details><summary> Random Task Sizes </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYSTRATEGY_VAR_False_True_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities and Sizes </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYSTRATEGY_VAR_True_True_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
</details>

A similar closer look at the first 100 iterations of the same experiments, but with each graph now showing differences in performance for the same evolution strategy with different task randomizations.

<details><summary> Task Randomization by Evolution Strategy </summary><br>

  * <details><summary> NO_RESTRICTIONS </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYRANDOMNESS_NO_RESTRICTIONS_VAR_VAR_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
  * <details><summary> ALL_RESTRICTIONS </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYRANDOMNESS_ALL_RESTRICTIONS_VAR_VAR_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
  * <details><summary> CROSSOVER_BY_ASSIGNMENT_ONLY </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYRANDOMNESS_CROSSOVER_BY_ASSIGNMENT_ONLY_VAR_VAR_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
  * <details><summary> CROSSOVER_BY_GROUP_ONLY </summary><br>
      <img src="images/fitness/randomness_zoom/NOFIT_BYRANDOMNESS_CROSSOVER_BY_GROUP_ONLY_VAR_VAR_p200_a10_g10_i1000_r100.png" width = "100%">
    </details>
</details>

### Observations

The observations are the same as earlier, but the second set of graphs makes the resilience of each strategy to task randomization more clear.

In particular it is observed that:
* `CROSSOVER_BY_ASSIGNMENT_ONLY` optimizes quickly regardless of randomization, with varying results in long-term optimization.
* `CROSSOVER_BY_GROUP_ONLY` optimizes better long-term, with only the speed of optimization affected by randomization.

---

# Population and Task Sizes

In this section, the performance of non-trivial evolution strategies will be evaulated on varying population sizes, number of tasks and group sizes.

> By definition, `NO_RESTRICTIONS` cannot be optimized for these parameters as it does not divide the population into groups nor impose any restrictions on reproduction.

## Population Size vs Number of Tasks

How does changing population size and number of tasks affect each evolution strategy? 

**Population Parameters:**

> Format: `MIN : STEP : MAX`
>
> * `N = 100 : 100 : 600`
> * `T = 10 : 5 : 60`
>
> Only combinations where `N % T = 0` are valid.

**Evolution Parameters:**

> * `ASSIGNMENT_STRATEGY = ASSIGNMENT_PRIORITY`
> * Number of iterations: `100`

**Aggregation Parameters**

> * Number of simulation runs = `10`
> * `FITNESS_AGGREGATION_TYPE = AVERAGE`

### Results

> Note that darker colors represent higher Population Fitness.

<details><summary> ALL_RESTRICTIONS </summary><br>

  * <details><summary> No Task Randomization </summary><br>
      <img src="images/tuning/pt/ALL_RESTRICTIONS_False_False_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities </summary><br>
      <img src="images/tuning/pt/ALL_RESTRICTIONS_True_False_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Sizes </summary><br>
      <img src="images/tuning/pt/ALL_RESTRICTIONS_False_True_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities and Sizes </summary><br>
      <img src="images/tuning/pt/ALL_RESTRICTIONS_True_True_i100_r10.png" width = "100%">
    </details>
</details>

<details><summary> CROSSOVER_BY_ASSIGNMENT_ONLY </summary><br>

  * <details><summary> No Task Randomization </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_ASSIGNMENT_ONLY_False_False_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_ASSIGNMENT_ONLY_True_False_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Sizes </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_ASSIGNMENT_ONLY_False_True_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities and Sizes </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_ASSIGNMENT_ONLY_True_True_i100_r10.png" width = "100%">
    </details>
</details>

<details><summary> CROSSOVER_BY_GROUP_ONLY </summary><br>

  * <details><summary> No Task Randomization </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_GROUP_ONLY_False_False_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_GROUP_ONLY_True_False_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Sizes </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_GROUP_ONLY_False_True_i100_r10.png" width = "100%">
    </details>
  * <details><summary> Random Task Priorities and Sizes </summary><br>
      <img src="images/tuning/pt/CROSSOVER_BY_GROUP_ONLY_True_True_i100_r10.png" width = "100%">
    </details>
</details>

### Observations

* `ALL_RESTRICTIONS`
  * A smaller number of tasks for a larger population (larger `N / T` ratios) produces better results. In other words, the larger the niches, the better the results.
  * When task sizes are randomized, performance drops significantly for smaller niches whereas larger niches have a smaller drop.
* `CROSSOVER_BY_ASSIGNMENT_ONLY`
  * Performance is consistently excellent if task sizes are not randomized.
  * If task priorities are randomized, a small drop in performance can be seen as the population size gets larger, even for the same `N / T` ratio.
  * If task sizes are randomized, and especially if task priorities are also randomized, performance drops significantly.
    * The more the number of tasks (lower `N / T` ratios), the more the performance drops.
    * Interestingly, larger populations see lower drops in performance for the same `N / T` ratios.
* `CROSSOVER_BY_GROUP_ONLY`
  * If task sizes are not randomized, performance stays consistent, with small drops for smaller `N / T` ratios.
  * If task sizes are randomized:
    * Larger populations show better performance for the same `N / T` ratio, similar to `CROSSOVER_BY_ASSIGNMENT_ONLY`.
    * A very interesting pattern appears when the `N / T` ratio changes: Performance is higher for both small and large `N / T` ratios, with a drop in performance for in-between values. This pattern becomes more prominent when task priorities are also randomized.

      > It is not understood why this pattern is observed.

## Number of Tasks vs Number of Groups

So far, all non-trivial evolution strategies have divided the population into as many groups as number of tasks, but with evolution strategy `CROSSOVER_BY_GROUP_ONLY`, there is an additional parameter for optimization: Number of groups to divide the population into.

> * `NO_RESTRICTIONS` does not have this parameter by definition.
> * `ALL_RESTRICTIONS` must have at least as many groups as number of tasks by definition, and adding more groups will only create redundant niches.
> * `CROSSOVER_BY_ASSIGNMENT_ONLY` does not have a concept of groups to begin with, with groups created dynamically in each generation based on task assignment for the purpose of controlling reproduction.

This unique experiment will be run with the following parameters:

**Population Parameters:**

> * `N = 600`
>
> Format: `MIN : STEP : MAX`
>
> * `T = 10 : 5 : 60`
> * `T' = 10 : 5 : 60` (number of groups)
>
> Only combinations where `N % T = 0` and `N % T' = 0` are valid.

**Evolution Parameters:**

> * `EVOLUTION_STRATEGY = CROSSOVER_BY_GROUP_ONLY`
> * `ASSIGNMENT_STRATEGY = ASSIGNMENT_PRIORITY`
> * Number of iterations: `100`

**Aggregation Parameters**

> * Number of simulation runs = `10`
> * `FITNESS_AGGREGATION_TYPE = AVERAGE`

### Results

> Note that darker colors represent higher Population Fitness.

<details><summary> No Task Randomization </summary><br>
  <img src="images/tuning/gt/False_False_p600_i100_r10.png" width = "100%">
</details>
<details><summary> Random Task Priorities </summary><br>
  <img src="images/tuning/gt/True_False_p600_i100_r10.png" width = "100%">
</details>
<details><summary> Random Task Sizes </summary><br>
  <img src="images/tuning/gt/False_True_p600_i100_r10.png" width = "100%">
</details>
<details><summary> Random Task Priorities and Sizes </summary><br>
  <img src="images/tuning/gt/True_True_p600_i100_r10.png" width = "100%">
</details>

### Observations

* Creating less groups than number of tasks produces noticeably worse results.
  * This is expected as larger groups have to accommodate multiple tasks, and therefore have limitations similar to the evolution strategy `NO_RESTRICTIONS`.
  * Interestingly, randomizing task priorities causes a larger drop in performance than randomizing task sizes does. This is the only scenario among all results so far where this pattern is observed.
* When more groups than tasks are created:
  * There is little effect if task priorities are not randomized.
  * Randomizing task sizes has no effect on performance.
  * If both task priorities and task sizes are randomized, there is a small improvement in performance if more groups are created. In other words, smaller groups produce better results.

---

# Key Results

Below are the key results from this research.

In populations with specialization of labor and greedy assignment of tasks based on priority:
* Artificial niche creation is a suboptimal strategy for long-term optimization of population fitness.
* Individuals should always be allowed to be assigned to whatever task requires them the most.
* If it is known ahead of time that the number of individuals required for each task will not change (or see little change) over time, the best strategy is to restrict reproduction in each generation to only between individuals that were assigned the same task in that generation.
* If the number of individuals required for each task can change (or will change), the best strategy is to divide the population into at least as many groups as there are number of tasks and restrict reproduction to individuals within the same group.
  * Additionally, if the priorities of tasks may also change over time, it is recommended to create as many groups as possible for best results.

---
