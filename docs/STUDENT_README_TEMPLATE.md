# CS453 AI Project - Campus Delivery Agent

**Student:** Layla Omar Ibrahim - 09231155
**GitHub username:** m09231155-layla
**Project choice:** Campus Delivery
**Assigned variant:** Variant 2, Start: S, Target: E, Removed edge: C-F

## Open the notebook

[Open in Colab](https://colab.research.google.com/github/m09231155-layla/Layla-Ibrahim09231155/blob/master/project.ipynb)

Private repositories require authorized access; this link does not make the project public.

## Task and scope

The Campus Delivery Agent is a simulated agent that delivers items across a campus. It observes its current location, identifies available legal movements, and selects actions to reach the assigned destination.

The agent uses search algorithms to find a route from the starting location to the target location. When it reaches the target, it performs a service action to complete the delivery task.

This project is a software simulation only. It does not include a physical robot or a user interface.

## Files and environment

- `project.ipynb`: Agent simulator, BFS, A\*, assigned mission outputs, and explanations.
- `README.md`: Project overview and run instructions.
- `docs/`: Project documentation and README template.
- `references/`: Course reference notebooks.

Python 3 / Google Colab CPU. The required two-week checkpoint uses only Python's standard library. The Python version is recorded in the notebook.

## Run steps

1. Open `project.ipynb` in Colab using authorized GitHub access, or download it and use Colab's Upload tab.
2. The initial graph and assigned variant are defined in the notebook. No additional data files are required.
3. Restart the session and run all cells in order.
4. Inspect the BFS and A\* assigned mission outputs, including the route, number of moves, service action, and task completion status.

## Progress

| Milestone           | Date         | Commit link                                                                                                                      | Evidence                           |
| ------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| Setup               | Nov 9, 2026  | [Initial commit](https://github.com/m09231155-layla/Layla-Ibrahim09231155/commit/3ce4ba901abeb95551b3013d78875f4c17ab9720)       | Initial project uploaded           |
| Agent and simulator | Nov 9, 2026  | [PEAS and Environment](https://github.com/m09231155-layla/Layla-Ibrahim09231155/commit/eea95247caf0218168eb37e2f7b9c2d294ca34d5) | PEAS and environment explained     |
| BFS baseline        | Nov 9, 2026  | [BFS implementation](https://github.com/m09231155-layla/Layla-Ibrahim09231155/commit/247cbca6c49c92d6ef4a3dffbd48a799f67f97f7)   | BFS implementation completed       |
| A\* search          | Nov 10, 2026 | [A\* implementation](https://github.com/m09231155-layla/Layla-Ibrahim09231155/commit/377ea790749cd9907e4fa06be8ab8b902dc8be0a)   | A\* heuristic and assigned mission |
| Final verification  | Nov 13, 2026 | [Verification commit](https://github.com/m09231155-layla/Layla-Ibrahim09231155/commit/1e3376881fee23f23cd3eea4ac988769e57cc030)  | Run-all verification commit        |

The final commit link is submitted in Classroom; do not require a commit to contain a link to itself.

## Search methods

BFS (Breadth-First Search) is an uninformed search algorithm. It explores possible paths level by level until it finds a path to the goal. In this project, BFS is used to find a route from the starting location to the target.

A\* (A-Star Search) is an informed search algorithm. It uses the path cost and a heuristic to estimate the remaining distance to the goal.

The evaluation function is:

**f(n) = g(n) + h(n)**

- `g(n)`: Actual cost from the start node to the current node.
- `h(n)`: Estimated cost from the current node to the goal.

The supplied heuristic is admissible because it does not overestimate the actual remaining cost.

Both algorithms are used for the assigned mission: Start S, Target E, with edge C-F removed. Their outputs include the route, number of moves, service action, and task completion status.

## Sources and assistance

The project uses the CS453 two-week project workbook, the provided starter template, and the course reference notebooks.

AI assistance was used to understand the project requirements, explain programming concepts, and review code and errors.
