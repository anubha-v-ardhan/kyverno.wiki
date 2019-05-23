Before starting a task, we need to think it over well and create the only right solution that will allow us to achieve the goal without compromising the existing functionality. The process of preparing for the task is divided into stages:
1. **Strict specifications**.
Before writing the code, an exact feature specification must be written to the issue and discussed. We must work exactly according to the specification and not change it on the go to eliminate confusion between team members.

2. **Architectures**.
For complex features, we create architectures in the form of UML diagrams. Diagrams visualize our thoughts, as well as specifications, but provide more details to the developer. With the help of diagrams, we solve possible problems before they arise. Also, using diagrams, we can divide the feature into components and schedule individual tasks for their implementation.

3. **Separation**.
Each issue describes a global task that can be divided into subtasks. When the big issue already has a clear specification and, possibly, an architecture, it can be divided into separate **stages** and be carried out sequentially. The stage of performing the task is the merge to **develop** branch. We can create a branch for each stage, but we can also create pull requests sequentially from the same branch that is created for the issue. **We do not mix work on several tasks in one branch.**

Following these simple rules, we can work effectively without interfering with each other, and keep the project in the best possible shape all the time.