## Who we are?

Welcome to the KAIRA-KIT 🤖

🤖 We are a student group from Karlsruhe (Germany), which is developing a humanoid
👀 Some KAIRA repositories are open source and we are happy for any contributions. Just create a PR 
🍪 We have been participating to Hackathons see y'all there

## Repositories

| Repository | Purpose |
|---|---|
| [Go2_nav_simulation](https://github.com/KAIRA-KIT/Go2_nav_simulation) | Gazebo simulation of the Unitree Go2 quadruped in an aws warehouse |
| [LUCY_simulation](https://github.com/KAIRA-KIT/LUCY_simulation) | MuJoCo simulation for the flagship project LUCY: a dual-gait anthropoid |
| [UR_simulation](https://github.com/KAIRA-KIT/UR_simulation) | MuJoCo simulation for the UR10e and UR5e robot arms |
| [lucy_v1_optimization_script](https://github.com/KAIRA-KIT/lucy_v1_optimization_script) | Optimization script for Lucy's link lengths, joint axis positions and center of mass |
| [draft](https://github.com/KAIRA-KIT/draft) | DRAFT: a parametric tool for robot design exploration |
| [wbk_hack_challenge2](https://github.com/KAIRA-KIT/wbk_hack_challenge2) | Hackathon challenge 2: factory floor mapping to improve simulation environments for physical AI training |
| [wbk_hack_1](https://github.com/KAIRA-KIT/wbk_hack_1) | Hackathon challenge 1 |
| [ERH-Hackathon](https://github.com/KAIRA-KIT/ERH-Hackathon) | ERH hackathon code and assets for the mobile trunk of Team "KAIRA Kreators |
| [demo_project](https://github.com/KAIRA-KIT/demo_project) | Demo project for the demonstration in front of the Mensa |

## Contribution guidelines

### Tasks

Every piece of work is tracked as a task with a unique identifier. Identifiers are counted up sequentially (`1`, `2`, `3`, ...).

### Branches

Never commit directly to `main`. For each task, create its own branch so that work happens in isolation and merge conflicts in `main` are avoided.

Branches are named as follows:

```text
<task identifier>-<first name>-<last name>
```

Example: `19-youssef-adham`

Create and switch to your branch from an up-to-date `main`:

```bash
git checkout main
git pull
git checkout -b <task identifier>-<first name>-<last name>
```

### Pushing changes

Use the following steps to push your work to your branch:

1. Stage the files you want to commit. Stage individual files or whole folders, or use `git add .` to stage everything:

   ```bash
   git add <files or folders>

   #or to stage all changes
   git add .
   ```

2. Commit with a descriptive message consisting of a title and a description:

   ```bash
   git commit -m "<type>: <title>" -m "<description>"
   ```

   The title starts with a commit type, followed by a short, descriptive message. Keep the title to a maximum of 50 characters if possible. The description is mandatory and explains what changed and why.

   Common commit types:

   | Type | Use it when |
   | --- | --- |
   | `feat` | adding a new feature |
   | `fix` | fixing an existing bug |
   | `docs` | changing documentation, e.g. the README |
   | `style` | changing formatting only, without affecting the code logic |
   | `refactor` | restructuring code without changing its behavior |
   | `test` | adding or adapting tests |
   | `chore` | maintenance work, e.g. dependencies or build setup |

   Example:

   ```bash
   git commit -m "fix: adapt PD values of low level controller" -m "The previous PD values were tuned for the Unitree G1. Since we deploy LUCY with different actuator types, they led to a lot of oscillations around the target joint values."
   ```

   Every commit needs a title and a description. Do not use vague messages such as `minor changes` or `fix stuff`. A merge request that contains a non-descriptive commit or a commit without a message will be rejected.

   If you want to look up how to write good commit messages, see [The Art of Writing Meaningful Git Commit Messages](https://medium.com/@iambonitheuri/the-art-of-writing-meaningful-git-commit-messages-a56887a4cb49).

3. Push your branch:

   ```bash
   git push
   ```

   On the first push of a new branch, set the upstream with `git push -u origin <task identifier>-<first name>-<last name>`.

### Merge requests

When your task is finished, open a merge request (GitHub calls it a "pull request") from your branch into `main`.

Every merge request needs at least one approval from the `Reviewers` team before it can be merged. Request a review once your branch is ready, and address any requested changes.

Only members of `Reviewers` can merge into `main`. If you are not on that team, ask a reviewer to merge your request once it has been approved.

Before merging, make sure the CI workflows pass on your merge request. This is currently not enforced automatically, since that requires either a paid GitHub plan or making the repository public, neither of which we want right now, so reviewers must check it manually.

<!--
**Here are some ideas to get you started:**

🙋‍♀️ A short introduction - what is your organization all about?
🌈 Contribution guidelines - how can the community get involved?
👩‍💻 Useful resources - where can the community find your docs? Is there anything else the community should know?
🍿 Fun facts - what does your team eat for breakfast?
🧙 Remember, you can do mighty things with the power of [Markdown](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
-->
