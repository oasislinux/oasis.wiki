## Pulling new updates from oasis build repository

	git pull

## Managing externally built software

Create a new staging directory in which to update the software contents. If you
are adding new software, choose a new branch name, otherwise, use the existing
branch name.

	git -C / worktree add --detach --no-checkout $PWD/stage
	git -C stage symbolic-ref HEAD refs/heads/somepackage 

In this worktree, install the new package contents to the staging directory and
commit the result.

	make install DESTDIR=$PWD/stage
	git -C stage add .
	git -C stage commit -m 'somepackage X.Y'

To delete a package instead, just commit the empty contents.

	git -C stage commit -m 'delete somepackage'

Finally, merge the software into /.

	git -C / merge --allow-unrelated someotherpackage
