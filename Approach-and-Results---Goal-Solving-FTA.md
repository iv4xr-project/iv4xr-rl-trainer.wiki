## Approach

We trained and fine-tuned algorithms to cover the powerplant intrusion use case. Our objective is to train an agent to reach a particular area of the map, that could be the powerplant’s control room entrance, while avoiding the environment defense strategy. This defense strategy is set-up by the end user of Thales AVS SUT, who positions cameras and scripts moving guard patrols in the whole infrastructure. When trained, the RL agent is used to assess the quality of the infrastructure’s defense strategy.
For its experiments, Thales SIX uses its own training simulation engine, SE-Star, that models the same scenario and offers the same interfaces than Thales AVS target SUT. For the first exploratory works, we define a similar toy scenario on a simple maze map, where we can vary the difficulty of the scenario. We can also test different hypotheses on the agent’s sensing capacity.

On the toy map, Thales SIX adapted the TD3 algorithm and fine-tuned the reward function and exploration strategy during the training. 

_Exploration strategy:_ The action space is the point in the map the intruder should aim to, using a pathfinder solver. Given this definition, ε-greedy exploration was found to work better than the original Gaussian-based exploration of vanilla TD3. In the ε-greedy exploration, with ε probability, the direction of the intruder is sampled uniformly at random in the entirety of the map.

_Reward function:_ The original reward of the problem is a sparse one where a reward of 1 is given for a successful intrusion, -1 for a detection, and 0 otherwise. With a denser reward, suggesting to the intruder than getting closer to the goal is positive, we obtained better results. Additionally, in a curriculum learning fashion, we used a non-stationary reward where the cost of detection was incrementally increased to first let the agent learn his way through the maze and then learn on top how to avoid the guards.

With around 1 million interactions with the environment, we manage to learn successful intrusion strategies on the 3- and 4-guards scenarios.

## Illustration

In this video, we can see several test episodes of the (red unit) trained agent in the maze environment with 4 guards. It is able to adapt to different starting positions of itself and the guards. Sometimes the position of the agent seems to overlap with the guards (blue units) field of view, but the intruder is using the walls to hide from the guards. The visualization of the field of view does not consider occlusions with the walls, whereas their detection model does. 

https://github.com/iv4xr-project/iv4xr-rl-trainer/wiki/videos/4guards_maze_td3.mp4
