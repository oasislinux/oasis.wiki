## Adding a new user

Currently, you must manually choose a UID/GID, and manually edit
`/etc/passwd`, `/etc/group` and `/etc/shadow`.

	echo "$USER:x:$UID:$UID:$NAME:/home/$USER:/bin/ksh" >> /etc/passwd
	echo "$USER:x:$UID:$GROUPS" >> /etc/group
	echo "$USER:*:::::::" >> /etc/shadow
	mkdir /home/$USER
	chown $USER:$USER /home/$USER
	passwd $USER

## Enabling sshd

First, generate host keys, then activate the `sshd` service.

	ssh-keygen -A
	perpctl A sshd
