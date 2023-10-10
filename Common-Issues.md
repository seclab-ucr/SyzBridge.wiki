## Deploy Distro Image
1. `gtk initialization failed`

When launching the qemu, no graphic pops up, the error shows `gtk initialization failed`.
This is likely due to the failure to enable X11 forward on your terminal. 

X11 tutorial for [Windows](https://superuser.com/questions/119792/how-to-use-x11-forwarding-with-putty), [Linux](https://unix.stackexchange.com/questions/12755/how-to-forward-x-over-ssh-to-run-graphics-applications-remotely), [MacOS](https://www.cyberciti.biz/faq/apple-osx-mountain-lion-mavericks-install-xquartz-server/).

This issue can also occur if your terminal does not support X11 forwarding.


## Upstream Linux Compilation
1. Corrupted Linux kernel source folder

It's possible to mess up the Linux kernel source code after multiple cases build and clean the source code many times. If a kernel compilation fails, try to see the status of the source code first: `git status`.

You will see all the modified files and make appropriate adjustments to them. If it's still not working, try `git stash` and `git stash --all` to remove all the unstaged changes. If the compilation still fails, try `git reset --hard HEAD` to reset the kernel source code to the initial status.