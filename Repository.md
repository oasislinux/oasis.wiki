## Pulling new updates from oasis build repository

If your build target repository is /, merge the updates.

	git -C / merge oasis

Otherwise pull from your build target repository.

	git -C / pull

## Managing externally built software

Create a new staging directory in which to update the software contents.
If you are adding new software, choose a new branch name, otherwise, use
the existing branch name.

	git -C / worktree add --detach --no-checkout $PWD/stage
	git -C stage symbolic-ref HEAD refs/heads/somepackage 

In this worktree, install the new package contents to the staging
directory and commit the result.

	make install DESTDIR=$PWD/stage
	git -C stage add .
	git -C stage commit -m 'somepackage X.Y'

To delete a package instead, just commit the empty contents.

	git -C stage commit -m 'delete somepackage'

Finally, merge the software into /.

	git -C / merge --allow-unrelated someotherpackage

## Pruning tree history

If you recompile your system with different flags or compiler, or just
gradually update packages over time, you may end up with a large root
repository. To fix this, you can prune the history by making a new
commit with the same tree as master, but with the branches we care about
as direct parents. Then, mark the commits of those branches as shallow,
and prune everything else.

	cd /
	commit=$(git commit-tree 'HEAD^{tree}' -m 'Prune tree' -p branch1 -p branch2)
	git reset $commit
	git show-ref -s branch1 branch2 > .git/shallow
	git reflog expire --expire-unreachable=all --all
	git gc --prune=all --aggressive
