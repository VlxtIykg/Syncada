### Cloning the repository

```bash
git clone https://github.com/VlxtIykg/Syncada.git ./Syncada && git submodule init;
```

> [!TIP]  
> Or do it all in one line  

```bash
git clone --recurse-submodules https://github.com/VlxtIykg/Syncada.git ./Syncada;
```

### Pushing the main repo check

```bash
git push --recurse-submodules=check; # Try to use this always
```

> [!NOTE]  
> git config push.recurseSubmodules check; # Should be default.  
> This makes the local config check if your sub-repository are pushed.  

### Pushing the main repo forcefully

```bash
git push --recurse-submodules=on-demand; # Try not to run this unless you're sure.
```

> [!CAUTION]  
> git config push.recurseSubmodules on-demand; # Should be default.  
> This pushes all the sub repostiories in the current main repository  

### Pulling submodule updates

Pulling is a bit complicated.
If you're a dev/user pulling from remote to get MY updates that happens to be the most recent commit.
Then you would have to run `--remote` instead of `--init --recursive` .
However there are dangers to that and alongside that; what happens if YOU have your own changes..? [READ HERE!](Pulling submodule updates v2)

```bash
git pull && git submodule update --init --recursive; # --init and --recursive is optional since we do not have nested submodules and unlikely to add new submodules but rather a directory under the same repo.
```

> [!NOTE]  
> This pulls (fetch ref) then updates inner sub modules. Without the second command, it will only pull changes not reflect and write to file!  
> [!TIP]  
> git config submodule.recurse true # Config to always run git pull with `--recurse-submodules`  
> This makes the local config automatically pull with --recurse-submodules flag  
> Or do it all in one line  

```bash
git pull --recurse-submodules
```

### Pulling submodule updates v2

Yes this is also pulling updates but will be a bit more indepth, expand it if need.
<details>
  <summary>More info on updating submodules</summary>
  <h2>To save yourself the hassle just read <a href="#Merge">merge</a>.</h2>  
  When you update to latest changes from **remote**, your current branch will be a commit hash being the "HEAD" of what the remote latest commit is.
  This "detached HEAD" state may lead to code loss because by nature it is not a working branch; so changes are not tracked.
  We achieve this "detached HEAD" by updating remote.

  ```bash
  git pull && git submodule update --remote;
  git reflog;
  ```

  ```zsh
  * c87d55d  (HEAD detached at c87d55d) 
  | 
  | d41f3a2  some older commit 
  | 
  | a7b2f19  initial commit 
  ```

  We're detached.

  ```bash
  git checkout main; # We're normally on the main branch for submodule. Main repository (this repo) has Megamind as it's main branch.
  ```

  ```zsh
  * 92c7337  main tip (HEAD)
  | 
  | c87d55d detached HEAD commit 
  | 
  | d41f3a2    
  ```

  Then now we have to deal with c87 being detached.  

  ```bash
  git merge c87d55d; # This gives an extra commit being the merge commit.
  ```

  or

  ```bash
  git rebase c87d55d; # This makes it a linear history where it looks like stacked jenga without an extra commit.
  # However I dislike this as one it can remove previous commits including but not limited to rebasing at wrong commit history.
  # git is also unable to verify the person who rebased is the person who rebased which can cause verification issue and signing issues. (More on web)
  ```

## What if we can skip all this merging?

## Oh wait we can!?

### Merge<a id="Merge"/>

  ```bash
  git submodule update --remote --merge
  ```

  ```zsh
  *   f906e16      merge commit    (main)
  |\
  | * 92c7337      remote changes  (origin/main)
  * | c87d55d      Unicode support (local)
  |/
  | d41f3a2        some previous commit that isn't head
  ```

  It automatically creates the merge commit and checks out to stable.
  > [!CAUTION]
  > Please just use this and ensure you were already on the main branch (or w/e branch you are trying to merge into) before merging; else checkout to main then run above command.

  ```bash
  git config alias.supdate 'submodule update --remote --merge'
  ```

  > [!TIP]
  > Create an alias to auto merge outstanding updates!

## Rebasing eh?

  ```bash
  git submodule update --remote --rebase
  ```

  ```zsh
  * 92c7337  Remote changes                         (main)
  * c87d55d  previous main latest commit            (local)
  * d41f3a2  some previous commit that isn't head 
  ```

  Makes it look like a merge never happened and it always worked. Can break stuff and lose data if not careful.
</details>

### Pulling submodule updates v3

Pulling in the actual changes from remote repository as a whole step-by-step.

```bash
git pull --recurse-submodules;
cd Verso && git checkout main && cd ../;
git submodule update --remote --merge Verso;
# git submodule update --remote --rebase; if you really like rebasing/auto squash
cd Gobbler && git checkout main && cd ../;
git submodule update --remote --merge Gobbler;
```

## Commit difference

```bash
git sdiff
```

> [!TIP]  
> git config alias.sdiff '!'"git diff && git submodule foreach 'git diff'"  
> This creates an alias that lets you easily diff your modules!  

# For more information [read the git scm book!!!](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
