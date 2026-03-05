
> [!TIP]
>
> For an introduction to Genetic Algorithms and details about experimental setup in the Evolution Sandbox, head over to [[the overview | The Evolution Sandbox]].

> [!IMPORTANT]
>
> For consistency, all experiments in this report will use the following hyper-parameters for the underlying Genetic Algorithm:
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

In the case of a single task, assignment is trivial: All individuals are assigned the same one task.

Below is the result of evolution with the following population parameters:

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

(TODO)
