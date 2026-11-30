# Crowd simulation at a train/platform interface

An agent-based simulation of passengers getting on and off a train through a single door, with a small interface to run scenarios and analyse the results. Written in Python with Aden Elmi, as a project at École des Ponts ([his copy](https://github.com/Aden1101/crowd-simulation)).

<p align="center">
  <img src="docs/simulation.gif" width="460" alt="Passengers leaving the train, then others boarding">
</p>

The passengers who board (red) wait while those getting off (blue) leave, then enter and spread out inside the train. The background shows the local density.

## Model

Each agent is a disc with its own radius and a goal. At every time step it samples about thirty candidate directions, random ones plus a few aimed at its goal, scores the position each one leads to, and takes the best. A move that would overlap another agent or go through a wall is rejected, and an agent with no valid move stays where it is.

The score is a cost with three terms:

| Term | Weight | Effect |
|:--|:--|:--|
| Distance to the goal | `alpha` | pulls the agent towards the door, then towards its spot |
| Proximity to other agents | `beta` | keeps agents apart, more strongly between passengers of different groups |
| Change of direction | `gamma` | penalises zigzags, as `gamma * (1 - cos θ)` between two successive velocities |

There are three kinds of agents:

- **Getting off** (blue): they go through the door and leave across the platform.
- **Boarding** (red): they wait on the platform while passengers are getting off, how long depends on a politeness parameter. Once inside they look for a less crowded cell of the density grid.
- **Staying on the train** (green): they keep their place, and step aside when the area around them gets too crowded.

Each run records how long each group takes to get through the door and how many passengers are still outside when the doors close.

## Running it

```bash
pip install -r requirements.txt
python main.py
```

The interface is in French and has two screens:

- **Scénarios de Simulation**: set `alpha`, `beta`, `gamma`, the number of passengers, the number of runs and the time at which the doors close, with or without the animation. Results are appended to `simulation_results.csv`.
- **Analyse de Simulations**: load a results file and plot the mean and the variance of the total time against the number of passengers.

`Stats_Test.py` plots, for each value of `alpha`, the cumulative distribution of the times stored in `alpha_cdf_results.csv`.

## Code

```
model/Simulation.py   agents, cost function, density grid
model/animation.py    runs a simulation, records the times, draws the animation
view/, controller/    the pygame interface
Stats_Test.py         batch runs and distribution plots
```
