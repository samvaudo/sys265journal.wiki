git:


the process is:

* git add . (adds all files in directory to commit)

* git commit -m <reason> (commits all added files, provides a reason)

* git push (pushes all committed files. Asks for username and passkey)

Other Commands:

* git pull (pulls the most recent push)

* git status (shows what version of the repo is saved, also shows what is committed)


RSA Keys:

To make an SSH Key, enter: 
* ssh-keygen -t rsa -C "<name>"

Note: DO NOT SAVE THE PRIVATE KEY TO THE CLOUD

SSH Login with RSA Keys:
* simply save the public RSA Key in /home/<username>/.ssh/authorized_keys on the host systmem and give 700 and 600 permissions to the .ssh and the /authorized_keys directories, respectively
* make sure the private key is in the /home/<username>/.ssh directory on the client directory
