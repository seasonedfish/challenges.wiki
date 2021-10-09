Here are detailed instructions on how to set up the repository and submit your solution.

We will follow the GitHub Standard Fork & Pull Request Workflow,
a method used by many open-source contributors.

## 1. First-time setup
If you haven't set up your repository before, follow these instructions to get started.

### Forking
> When you *fork* this repository, you create your own copy of it on Github. "Fork" is also a noun; your copy is a fork of the original.

- Click the `Fork` button.
![Fork button](https://i.imgur.com/mNwxW69.png)

### Cloning
- After forking the repository, you will be redirected to your fork. Click `Code` and copy the Git URI.
![Cloning the fork](https://i.imgur.com/skYyADc.png)

> If you don't use Eclipse, you probably know what to do from here. For the poor souls using Eclipse, I will explain how to clone your fork, since Eclipse somehow made this confusing.

- Click `File` → `Import...`
- Choose `Git` → `Projects from Git (with smart import)`, and click `Next`.
- Choose `Clone URI`, and click `Next`.
- In the `URI` field, paste in the URI that you copied. Click `Next`.
- Leave Branch Selection as it is, and click `Next`.
- Choose a place on your disk to store the repository, and click `Finish`.

## 1. Returning setup
> If your copy is called a fork of the original, the original is called the *upstream* of your fork.

If you've set up your repository before, follow these instructions to update your fork with the latest commits from upstream.
(If you just followed the previous section's instructions, skip this since you already have the latest commits.)

- Go to your fork's page on Github.

### If it says "This branch is x commits behind..."
- Sync your fork by clicking `Fetch upstream` → `Fetch and merge`.
![Fetch and merge](https://i.imgur.com/SkZS8OG.png)
- Then, in Eclipse, right-click the root directory (`challenges`) and click `Team` → `Pull`.

### If it says "This branch is even with..."
- You're all set: nothing needs to be done.

## 2. Branching
> With Git, we can create branches to separate lines of development.
> 
> Think of branching as clicking "Save As". 
> After we create a new branch,
> we can modify the files of the repository without affecting other branches
> until we're ready to merge our changes.
>
> It's considered good practice to create a new branch for each new feature,
> as it keeps your changes organized.
>
> Read [here](https://www.atlassian.com/git/tutorials/using-branches) to learn more about branches.

- In Eclipse, right click the root directory and click `Team` → `Switch To` → `New Branch...`
- Give it a name.
Branch names are conventionally `kebab-case` and describe the branch's goal,
e.g. `solve-challenge1`.
- Click `Finish`.

## 3. Working on the challenge
Now you can start working on the challenge!

- Fill in the stub for your challenge in `src/main/java`.
    - While you are working, regularly check in your work by committing and pushing.
- When you wish to test your solution:
    - Find its associated test class in `src/test/java`. For example, the test class for `Challenge1` is `Challenge1Test`.
    - Run the test class as a JUnit Test.
    - If you see 0 test failures, your solution works!

## 4. Opening a pull request
- Make sure all your changes are are committed and pushed.
- Then, go to your fork's Github page.
- Click `Compare & pull request`.
![Compare & pull request](https://i.imgur.com/feRNkPO.png)
- You will be redirected to a page where you can add a title and comment to the pull request.
When you're ready, click `Create pull request`.
- You're done!

## Epilogue
Congratulations, you have learned the GitHub Standard Fork & Pull Request Workflow! As mentioned earlier, this method is used by many open-source contributors. In general, it can be summed up as:

1. Creating a fork and cloning it
2. Creating a new branch for the change
3. Working on the change
4. Opening a pull request