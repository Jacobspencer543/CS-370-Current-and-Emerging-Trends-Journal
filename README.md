# Pirate Intelligent Agent

CS 370: Current/Emerging Trends in Computer Science

This project trains a pirate agent to find the treasure in an 8x8 maze using deep Q-learning. The agent starts knowing nothing about the maze and learns the shortest path from rewards alone. It reached a 100% win rate at epoch 768 and passed the completion check, which tests every open cell as a starting point.

## What code was I given, and what did I write?

The starter code included the `TreasureMaze` environment, which handles the maze, the moves, and the rewards. It also included the `GameExperience` class for experience replay, the `build_model` function that builds the Keras neural network, and helper functions like `show`, `play_game`, `completion_check`, and `format_time`.

I wrote the `qtrain` function, which is the deep Q-learning training loop. Each epoch places the pirate on a random open cell and plays until it wins or loses. On each step, the agent uses an epsilon-greedy policy, so it takes a random valid move some of the time (exploration) and the model's best move the rest (exploitation). Each move gets stored in experience replay. The model then trains on a random batch of 50 past experiences. I added a target network that syncs with the main model every 50 epochs to keep training stable, and I set epsilon to decay over time so the agent explores less as it learns. Training stops once the win rate hits 100% and the completion check passes.

## What do computer scientists do, and why does it matter?

Computer scientists take real problems and turn them into something a computer can solve. That means modeling the problem, picking or building the right algorithm, and checking that it actually works. This project is a small version of that. A maze is a toy problem, but the same reinforcement learning approach is used in robotics, route planning, and game AI. Computer science matters because a lot of everyday systems run on these decisions, and when they're built well, they solve problems faster and at a larger scale than people can.

## How do I approach a problem as a computer scientist?

I start by breaking the problem into parts and figuring out what the inputs, outputs, and goal are. For the pirate agent, the state was the maze, the actions were the four moves, and the goal was the treasure. Then I look at what already exists. Here that meant learning the starter code and research like experience replay before writing anything new. After that I build a version that works, test it, and improve it based on results. My first training runs were slow and unstable, and adding a target network and tuning epsilon decay fixed that. I've learned to treat results like the epoch count as something that changes between runs, not a fixed answer.

## What are my ethical responsibilities to the end user and the organization?

To the end user, I'm responsible for building systems that are safe, fair, and honest about what they do. AI models learn from data and rewards, so a bad reward or biased training data can produce behavior that hurts people without anyone meaning for it to. That means testing models across different users and situations, protecting the data they collect, and being clear about what the system can and can't do. To the organization, I'm responsible for being honest about how well a model really performs, flagging risks early, and following privacy and security rules. A model that looks good in testing but fails in the real world can hurt both the users and the company's trust.
