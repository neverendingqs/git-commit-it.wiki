Branches can act like bookmarks for commits you would like to track. To demonstrate this:

* Create a new branch named `michelle` that points to `origin/master`:
  * `git branch -m michelle origin/main`
* Open up the following files:
  * `.git/refs/heads/michelle`
  * `.git/refs/remotes/origin/main`
* They should both have the same contents, which is a hash string of a specific commit
* Copy the hash string, and run the following to confirm it exists:
  * `git log <hash>`
* Open up the following files:
  * `.git/refs/heads/michelle`
  * `.git/refs/remotes/origin/all-you-wanted`
  * `.git/refs/remotes/origin/everywhere`
  * `.git/refs/remotes/origin/game-of-love`
* Notice that their contents are all different
* For each `.git/refs/remotes/origin/*` file
  * Replace ``.git/refs/heads/michelle``'s hash with its hash
  * Run `git tree` and observe that `michelle` branch now points to the the same commit as the file from where you copy its hash

Note: instead of commits, `HEAD` and `origin/HEAD` contains references to other references. In our case, they will point to `main` and `origin/main` respectively. This is important in gaining a deeper understanding of what `git reset` does.
