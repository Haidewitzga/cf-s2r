# cf-s2r

> Short project description goes here.

## How we use Git

- `main` is the working version of the project. **Nobody works directly on `main`.**
- For every task, you make a **new branch** from `main`, e.g. `anna/login-screen`.
- When the task is done, you open a **Pull Request** on GitHub and merge it into `main`.
- Then you start the next task with a new branch.

Keep branches small (a few days at most) and you'll almost never get merge conflicts.

---

## Every time you start working

All of this is in Visual Studio's **Git Changes** window (**View → Git Changes**) and the
branch picker in the **bottom-right corner**.

1. **Switch to `main`** (branch picker) and click **Pull** (↓ arrow).
2. **New task?** → **Git → New Branch…**, name it `yourname/what-you-do`, based on `main` → **Create**.
   **Continuing a task?** → switch to your branch in the branch picker.
3. **Work.** Every now and then: write a short message in Git Changes → **Commit All**.
4. **Before you stop:** click **Push** (↑ arrow). Always push, even if you're not done.

## When your task is done

1. Push your branch.
2. On GitHub, click the yellow **Compare & pull request** button → **Create pull request**.
3. Click **Merge pull request** → **Delete branch**.
4. Back in Visual Studio: switch to `main`, **Pull**, and start the next task with a new branch.

## Merge conflicts

They happen when two people change the same lines. To avoid them: keep branches short,
don't both work on the same file at the same time, and tell each other what you're working on.

If one happens, Visual Studio shows the files under **Unmerged Changes**. Double-click a file,
tick which version to keep (yours, theirs, or both), click **Accept Merge**, then **Commit** and **Push**.
Unsure? Ask your teammate, or click **Abort** to cancel and get help.

---

## Terminal version (optional)

```bash
git switch main          # go to main
git pull                 # get newest changes
git switch -c anna/task  # new branch
git add .                # after working: stage changes
git commit -m "message"  # save them
git push -u origin anna/task   # upload (later just: git push)
```
