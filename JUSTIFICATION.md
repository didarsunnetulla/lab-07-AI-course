# JUSTIFICATION — Which Route, and Why

## 1. What was held identical

In this assignment, I compared three approaches for finding an inventory ordering policy: Order-up-to, Value Iteration, and Q-learning.

I implemented the main algorithmic functions required for the assignment:

- `bellman_backup` for Value Iteration.
- `epsilon_greedy` for action selection in Q-learning.
- `q_update` for updating Q-values.

The notebook checks confirmed that both implementations passed:

- `check_bellman_backup`: all three tests passed.
- `check_q_learning`: all tests passed.

These checks test whether the functions follow the expected mathematical and programming rules. However, they do not prove that the algorithms will always find the optimal policy in every possible shop environment.

For the experiments, I used the lecture shop with the following parameters:

- Inventory capacity: 10 units.
- Initial inventory: 5 units.
- Selling price: 500 tenge.
- Unit cost: 300 tenge.
- Holding cost: 40 tenge.
- Shortage cost: 100 tenge.
- Discount factor: gamma = 0.95.
- Random seeds: 0–9, giving 10 seeds.

For the modified shop in Part 4, I introduced a fixed delivery cost of 300 tenge per delivery.

The three approaches were evaluated using the same shop conditions and scoring principle: expected discounted total reward. The comparison in Part 4 used the same ten seeds for the routes involving randomness.

There were some computational differences. Value Iteration uses the known transition model and does not require days of real-world experience. Q-learning learns through interactions with the environment. The Order-up-to sweep tests different target inventory levels through simulations.

In the fixed-fee comparison, the notebook reports 10 runs for Order-up-to, 1 run for Value Iteration, and 10 runs for Q-learning. Value Iteration is deterministic for the fixed model, while Q-learning and the sweep use random seeds.

## 2. Why each route behaves as it does

**Order-up-to**

The Order-up-to strategy follows a simple inventory control principle. It selects a target inventory level and orders enough units to reach that level whenever inventory falls below it.

In the original lecture shop, the best target level was 4, with an endless-shop score of 8,460.2 tenge. The notebook also reports a score of 8,415.9 tenge over the lecture's 100 days.

This method is easy to understand and implement, but it only considers a restricted family of policies. It cannot always represent the best action for every individual inventory state.

This limitation became clear in the modified shop with a fixed delivery fee of 300 tenge. The best Order-up-to strategy achieved 3,393.2 tenge, while Value Iteration achieved 5,289.4 tenge. The Order-up-to strategy therefore had a regret of 1,896.2 tenge.

**Value Iteration**

Value Iteration is based on dynamic programming and the Bellman optimality principle. It uses the transition probabilities and reward function to calculate the expected long-term value of each state.

The algorithm repeatedly updates state values by considering all legal actions and their expected future rewards. It then selects the action with the highest expected value.

In the original lecture shop, Value Iteration completed 386 sweeps and 25,476 state-action backups. Its final score was 8,460.2 tenge.

In the modified shop with a fixed delivery fee of 300 tenge, it completed 24,618 backups and achieved 5,289.4 tenge. Its policy orders up to 6 units when stock is 1 or lower.

These results support the expectation that Value Iteration can find a strong policy when the transition model and reward structure are known.

Its main limitation is that it requires access to an accurate model of the shop. If transition probabilities are unknown or the state space becomes too large, this approach may become difficult to use.

**Q-learning**

Q-learning is a model-free reinforcement learning method. It learns from interactions with the environment instead of requiring a complete transition table.

It updates Q-values using the observed reward and the estimated value of future actions. The epsilon-greedy strategy balances exploration and exploitation by sometimes choosing a random legal action and otherwise selecting the action with the highest estimated value.

The notebook uses epsilon = 0.2 and a learning-rate schedule with alpha = 0.5 and a half-life of 50.

In the original shop, one Q-learning run using seed 0 and 100,000 days achieved 8,460.2 tenge, with regret 0.0.

In the modified shop, Q-learning used 100,000 days per run across 10 seeds. Its mean score was 5,255.0 tenge, with a standard deviation of 51.1. Its mean regret was 34.4 tenge.

This result shows that Q-learning can approach the Value Iteration result, even without directly using the transition model.

However, Q-learning needs experience and its performance depends on the number of training days, learning rate, exploration rate, and random seed. With a smaller training budget, its results can be less reliable.

## 3. What was measured

The main comparison in Part 4 used the modified shop with a fixed delivery fee of 300 tenge per delivery.

The experimental settings were:

- Shop: lecture inventory shop, capacity 10.
- Initial inventory: 5 units.
- Fixed delivery fee: 300 tenge.
- Discount factor: gamma = 0.95.
- Random seeds: 10 seeds, from 0 to 9.
- Q-learning budget: 100,000 days per run.
- Q-learning exploration rate: epsilon = 0.2.
- Q-learning learning-rate schedule: alpha = 0.5, half-life = 50.
- Order-up-to sweep: 10 runs, using 33,000 environment steps.
- Value Iteration: 24,618 state-action backups.

The notebook printed the following results:

| Strategy | Runs | Mean score | Standard deviation | Mean regret |
|---|---:|---:|---:|---:|
| Order-up-to sweep | 10 | 3,393.2 | 0.0 | 1,896.2 |
| Value Iteration | 1 | 5,289.4 | 0.0 | 0.0 |
| Q-learning | 10 | 5,255.0 | 51.1 | 34.4 |

The Q-learning scores ranged from 5,126.0 to 5,289.4 tenge.

Value Iteration provided the reference optimum of 5,289.4 tenge for this modified shop. Regret measures the difference between this reference value and the score achieved by another strategy.

I compared regret rather than only raw scores because regret shows how far a strategy is from the best available value. A lower regret means that the strategy performs closer to the reference optimum.

Using the same random seeds for Order-up-to and Q-learning helps reduce the influence of random variation when comparing their performance.

I selected a fixed delivery fee of 300 tenge because it creates a clear difference between the restricted Order-up-to policy and the more flexible Value Iteration policy.

The notebook also includes a training-budget experiment. The executed results were:

| Q-learning budget (days) | Mean regret | Regret standard deviation | Maximum regret |
|---:|---:|---:|---:|
| 1,000 | 749.4 | 438.9 | 1,506.4 |
| 3,000 | 367.9 | 322.0 | 1,122.5 |
| 10,000 | 302.5 | 337.0 | 958.3 |
| 30,000 | 79.2 | 60.1 | 194.8 |

The results show that Q-learning regret generally decreases as the training budget increases. This supports the idea that the learning algorithm needs sufficient experience to produce a reliable policy.

The notebook also compares the sweep using approximately the same number of environment days. However, the 100,000-day budget row and the final results export cell were not completed in this notebook execution.

## 4. The choice, and what would reverse it

For the tested shop, I recommend Value Iteration when the shop manager has access to the transition probabilities, reward function, and other model parameters.

The main reason is that Value Iteration achieved the highest measured score of 5,289.4 tenge with zero regret relative to the reference optimum. It required 24,618 state-action backups and did not need real-world experience days.

Q-learning achieved a mean score of 5,255.0 tenge and a mean regret of only 34.4 tenge. This is a relatively small performance gap compared with the Order-up-to strategy.

However, Q-learning required 100,000 days of experience per run. Its results also varied across seeds, with a standard deviation of 51.1 tenge.

The Order-up-to sweep was the simplest method, but its mean score was only 3,393.2 tenge, with regret of 1,896.2 tenge. It was therefore less suitable for the modified shop when the goal was to maximize expected discounted reward.

The recommendation depends on what the shop manager knows:

- If the manager knows the transition model, Value Iteration is the strongest choice because it calculates a policy directly from the model.
- If the manager does not know the transition model but can collect experience, Q-learning is a practical alternative.
- If the manager needs a simple policy with minimal technical complexity, Order-up-to can still be useful.

My recommendation would change if the transition model were unavailable, inaccurate, or too large to calculate efficiently. In that situation, Q-learning could become preferable because it learns from experience.

If the available training budget were very small, Q-learning might not have enough time to learn a reliable policy. A simple Order-up-to strategy could then be a reasonable temporary solution.

Therefore, the best route depends on the available information, computational resources, and the cost of collecting experience from the shop.

## 5. What this comparison cannot settle

This experiment does not prove that one algorithm is always better for every shop.

The fixed-fee comparison used one shop configuration, a fixed delivery cost of 300 tenge, and 10 random seeds for the stochastic approaches.

The Q-learning results depend on the selected learning rate, exploration rate, and training budget. I did not test every possible combination of these parameters.

The standard deviation of Q-learning scores was 51.1 tenge. Its mean regret of 34.4 tenge is relatively small compared with this variation. Therefore, the measured difference between Q-learning and Value Iteration should not be interpreted as proof of a large practical performance gap.

The comparison also does not show how the strategies would behave under every possible demand distribution, inventory capacity, or delivery cost.

The budget experiment was only executed up to 30,000 days in the uploaded notebook. The 100,000-day budget result was not available in the completed output, so no conclusion about that final budget is included here.

To make the comparison more reliable, I would:

1. Run the experiment with more random seeds.
2. Test additional shop configurations and demand distributions.
3. Try different Q-learning learning rates and exploration rates.
4. Complete the 100,000-day budget experiment.
5. Test several fixed delivery fees.
6. Compare performance together with computational and real-world experience costs.

These limitations mean that my recommendation is specific to the tested shop and experimental settings. More experiments would be needed before applying the same conclusion to a different business.

## 6. AI-use declaration

I used ChatGPT as an AI assistant during this assignment.

AI assistance was used to understand the assignment requirements, explain the principles behind Order-up-to, Value Iteration, and Q-learning, and organize the decomposition and justification documents.

I also used AI to clarify the Bellman equation, Q-learning updates, epsilon-greedy exploration, regret, and the comparison of different inventory policies.

AI was used as a learning and writing-support tool. The code and experimental outputs were checked using the assignment notebook. The numerical results in this document were taken from the executed notebook outputs.

I am responsible for understanding the algorithms, checking the implementation, interpreting the experimental results, and reviewing the final submitted work.
