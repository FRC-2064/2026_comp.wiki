## Branching
All work should be done on its own branch.

`main`: This branch always contains the latest stable code. It should never be pushed to directly.

`feature/`: These branches are for creating large changes that add some utility. This would be like adding a subsystem, or a utility class.

`fix/`: These are for minor changes, such as PID tuning, constants changes, or other non structural changes.

`auto/`: These are for any added auto routines or registered named commands (see PPLib docs)

## Workflow

1. Pull the latest changes: `git checkout main` -> `git pull`

2. Create a branch. There are two ways to do this:
   - `git checkout -b feature/name-of-feature`
   - Open the issue on github and use the `create branch` button
   If using the first option, make sure to link the issue to the branch on github

3. Commit changes: Use a clear commit message. This should be a short description of what you did. something like "added PID constants for the flywheel subsystem"
4. Push: `git push origin feature/name-of-feature`

5. Pull Request: On github, open a pull request from your branch into main
