# Advent of Code 2025 · Python

My solutions to [Advent of Code 2025](https://adventofcode.com/2025), written in plain Python, plus a Pygame visualisation for Day 1.

| Day | Puzzle | Notes |
| --- | --- | --- |
| [1](Day_1.py) | Safe dial | Simulates the dial and counts both landings on and passes through `0`, with an animated Pygame visualisation (`SPACE` to pause, `Q` to quit) |
| [2](Day_2.py) | Product ID ranges | Finds IDs made of a repeated digit sequence, such as `6464` |
| [3](Day_3.py) | Battery joltage | Picks the digits that form the largest number from each bank |
| [4](Day_4.py) | Paper rolls | Grid neighbour counting to find accessible rolls |
| [5](Day_5.py) | Ingredient database | Parses ranges and IDs and checks which IDs fall inside a range |

## Running

Puzzle inputs are personal to each Advent of Code account and [shouldn't be shared](https://adventofcode.com/2025/about), so they aren't included. Save yours as `inputs/day1.txt`, `inputs/day2.txt` and so on, then:

```bash
python -m pip install -r requirements.txt   # pygame, only needed for Day 1
python Day_1.py
```

Each script prints its Part 1 and Part 2 answers.
