# DECOMPOSITION — The Task in Named Parts

## 1. The subproblems (Subproblem Identification and Boundaries)

The main task is to find the best inventory ordering policy for a shop using three different approaches: Order-up-to, Value Iteration, and Q-learning. The results must be compared under the same conditions, and the effect of changing one shop condition must be evaluated.

I divided the task into seven subproblems:

**1. Shop environment and model**

The first subproblem is to define the shop environment. It includes inventory levels, possible ordering actions, customer demand, delivery costs, and rewards. This part describes how the shop works and how its state changes over time.

**2. Common evaluation method**

The second subproblem is to create one evaluation method for all three policies. Each policy must be evaluated using the same initial inventory, demand conditions, reward function, and discount factor. This makes the comparison fair.

**3. Order-up-to policy**

The third subproblem is to test different order-up-to levels. The algorithm checks several possible target inventory levels and calculates the total expected reward for each one. The output is the best target level and its score.

**4. Value Iteration**

The fourth subproblem is to implement Value Iteration. It uses the shop model and Bellman equation to calculate the optimal value of each state. After the values are updated, the algorithm selects the best action for every state.

**5. Q-learning**

The fifth subproblem is to implement Q-learning. Unlike Value Iteration, Q-learning learns from interactions with the environment. It updates Q-values based on rewards and future estimated values, then creates a policy from the learned Q-table.

**6. Changed shop condition**

The sixth subproblem is to change one shop condition, such as the fixed delivery cost, and run the comparison again. This helps determine how sensitive the policies are to changes in business conditions.

**7. Results and recommendation**

The final subproblem is to compare the three policies, analyze their performance, and recommend which approach is most appropriate for the shop.

The boundaries between these subproblems are important. The shop environment defines the problem, the algorithms generate policies, and the evaluation method measures their performance. The evaluation method does not create policies, and the algorithms do not change the shop model during the base experiment.

I rejected combining all three algorithms into one large function because their logic is different. Keeping them separate makes the implementation easier to test, understand, and compare.

## 2. Inputs, outputs and data flow (Specification of Inputs, Outputs and Data Flow)

Each subproblem has specific inputs and outputs.

**Shop environment**

Inputs:
- Shop parameters.
- Initial inventory state.
- Available ordering actions.
- Demand distribution.
- Delivery and inventory costs.

Outputs:
- State transition probabilities.
- Rewards for state-action combinations.
- Legal actions for each state.

The transition probability structure has the shape `(n_actions, n_states, n_states)`. The reward structure has the shape `(n_states, n_actions)`. The legal-action mask has the shape `(n_states, n_actions)`.

**Common evaluation method**

Inputs:
- A policy.
- Initial state (inventory level 5).
- Discount factor gamma = 0.95.
- Shop environment and transition model.

Output:
- Expected discounted total reward (policy score).

The same evaluation method is used for all policies to ensure a fair comparison.

**Order-up-to policy**

Inputs:
- Shop environment.
- Candidate order-up-to levels.
- Initial inventory state.
- Evaluation settings.

Outputs:
- Score for each candidate target level.
- Best order-up-to level.
- Best policy score.

**Value Iteration**

Inputs:
- Transition probabilities.
- Reward matrix.
- Legal-action mask.
- Discount factor gamma = 0.95.

Outputs:
- Value function `V`, with shape `(n_states,)`.
- Action-value function `Q`, with shape `(n_states, n_actions)`.
- Policy, with shape `(n_states,)`.

The algorithm repeatedly applies the Bellman optimality update:

`V(s) = max_a [R(s,a) + gamma * sum(P(s'|s,a) * V(s'))]`

It stops when the values converge or the stopping condition is reached.

**Q-learning**

Inputs:
- Shop environment.
- Available states and legal actions.
- Rewards from interactions.
- Learning rate.
- Exploration rate (epsilon).
- Discount factor.

Outputs:
- Learned Q-table, with shape `(n_states, n_actions)`.
- Final policy.
- Training performance.

Q-learning updates its estimates using the reward and the maximum estimated future value:

`Q(s,a) = Q(s,a) + alpha * [r + gamma * max Q(s',a') - Q(s,a)]`

Illegal actions must not be selected.

**Changed shop condition**

Inputs:
- Original shop environment.
- Modified fixed delivery cost.
- The same three policy approaches.

Outputs:
- New policy scores.
- Difference between the original and modified results.
- Comparison of policy performance after the change.

**Data flow**

1. Define the shop parameters and environment.
2. Generate the transition and reward model.
3. Run the Order-up-to approach.
4. Run Value Iteration.
5. Train Q-learning.
6. Evaluate all three policies using the same evaluation method.
7. Change the fixed delivery cost.
8. Repeat the experiments and compare the results.
9. Write the final recommendation.

This structure allows each part to be tested separately and makes it easier to identify errors.

## 3. Constraints, assumptions and the reason for the split (Constraints, Assumptions and Justification of the Split)

**Constraints**

The comparison must follow several constraints:

- All three approaches must use the same shop environment.
- The initial inventory level must remain the same.
- The demand distribution must be consistent during the base comparison.
- The same reward function and discount factor must be used.
- All policies must be evaluated using the same scoring method.
- Only the selected shop condition should change in the modified experiment.
- Q-learning must respect the legal-action restrictions.
- The algorithms must return valid actions for every state.

**Assumptions**

The task uses the following assumptions:

1. The inventory level contains enough information to describe the current state of the shop.
2. Customer demand follows the defined demand distribution.
3. The shop environment remains stationary during each experiment.
4. Value Iteration has access to the transition probabilities and reward model.
5. Q-learning can learn through repeated interactions with the environment.
6. The discount factor is gamma = 0.95.
7. The fixed delivery cost is applied according to the shop's ordering rules.

**Why this decomposition was chosen**

I separated the task into environment modeling, policy generation, evaluation, and comparison because each part has a different responsibility.

The Order-up-to method tests a restricted family of simple policies. Value Iteration calculates an optimal policy using the known mathematical model. Q-learning learns a policy through experience without directly calculating the full optimal value function.

Keeping these parts separate makes the experiment more transparent. It also allows the same evaluation method to compare policies created by different algorithms.

One alternative would be to combine policy generation and evaluation into a single implementation. I rejected this approach because it could make the comparison unfair and make debugging more difficult.

**Most critical assumption**

The most critical assumption is that the inventory level is a sufficient Markov state. This means that the next state and reward depend on the current state and chosen action, rather than on the full history of previous events.

If this assumption is incorrect, the transition model may not describe the shop accurately, and the policies produced by Value Iteration and Q-learning may not be reliable.

Therefore, defining the state correctly is essential for the quality of the entire solution.
