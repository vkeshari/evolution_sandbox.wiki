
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

> It is recommended to familiarize yourself with this represenation as we will see it frequently in the following sections.

<details><summary> About this Figure </summary><br>

  * On the horizontal axis are individuals. There is one column for each individual in the population.
  * On the vertical axis are genes (or tasks corresponding to each gene). There is one row for each gene / task.

  > * Each individual `i` is represented by a vertical slice of 4 genes with each value corresponding to `v(i, g)` or `f(i, t)`.
  > * The scale on the right shows the color assigned to the gene values. Brighter colors represent higher activation for the gene (or higher fitness for the corresponding task) closer to `1`. Dimmer colors represent lower values closer to `0`.
  > * The task assigned to each individual (`a(i)`) is shown as a red bounding box around the individual's respective gene for that task.
  > * If tasks have priorities, they are ordered by priority on the vertical axis, i.e., `p(1) = 1, p(2) = 2, p(3) = 3, p(4) = 4`, with `1` as the highest priority.
  > * Parameters **Evolution Strategy**, **Random Assignment Priorities** and **Random Assignment Sizes** will be introduced in later sections.
</details>

<details><summary> View Figure </summary><br>
  <img src="images/population/intro/NO_RESTRICTIONS_False_False_p40_a4_g4_i0.png" width = "100%">
</details>

## Single-task Evolution

In the case of a single task, assignment is trivial: All individuals are assigned the same one task. Below is the result of evolution

 **Population Parameters:**

> * `N = 40`
> * `T = 1`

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

With multiple tasks, we need a strategy for task assignment. Three assignment strategies are explored below, along with their results on evolution.

**Population Parameters:**

> * `N = 40`
> * `T = 4`

### Random Assignment

For the baseline result, tasks are assigned at random.

<details><summary> Muti-task Evolution with Random Assignment </summary><br>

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

### Observations

Similar to single-task optimization:

* The most fit genes are selected in each generation,
* "Better" genes appear periodically due to mutation and are selected with higher priority, and
* The overall Population Fitness increases over time:
  * `F(0) = 0.52`
  * `F(10) = 0.70`
  * `F(100) = 0.72`
* However, `F` does not show as much improvement after `100` iterations as we saw in the single-task example.

### Greedy Priority-based Assignment

Tasks have priorities and are assigned in order of priority with the best available individuals.

<details><summary> Muti-task Evolution with Greedy Priority-based Assignment </summary><br>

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

### Observations

* In a counter-intuitive result, the overall Population Fitness decreases over time:
  * `F(0) = 0.69`
  * `F(10) = 0.66`
  * `F(100) = 0.60`
  * Longer-term, the overall Population Fitness plateaus at around `F(100+) = 0.60` .

#### What happened?

* Because higher-priority tasks get the best available individuals, the fitness score of each individual is not the "best" gene in its genome, but the value of the genome of the task assigned to it.
* If a task (regardless of priority) has individuals with the highest fitness scores, evolution will optimize for that task until a mutation creates an individual with an even higher priority that is assigned to another task.
* Evolution will therefore keep optimizing for one task at a time forever.

**This is why we must optimize multi-task evolution with higher-level strategies.**

Greedy Priority-based Assignment is the best representation of the real world, and we want it to produce results that are not only better than random assignment, but also close to or at-par with the results seen in single-task evolution.

### Assignment Matching

For completeness, let us also look at a third assignment strategy that models individuals and assignments as a **Stable Marriage Problem**, with assignment requirements prioritized over individuals' choices.

<details><summary> Muti-task Evolution with Assignment Matching </summary><br>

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

### Observations

* In a counter-intuitive result, the overall Population Fitness decreases over time:
  * `F(0) = 0.82`
  * `F(10) = 0.69`
  * `F(100) = 0.62`
  * Longer-term, the overall Population Fitness again plateaus at around `F(100+) = 0.60` .

#### The same issue

Once again, we see the same issue as in Greedy Priority-based Assignment above: The task with the "best" individuals assigned to it gets optimized for while other tasks have to settle for genes coding for the unused genes of those individuals.

---

# High-level Strategies for Multi-task Optimization

(TODO)
