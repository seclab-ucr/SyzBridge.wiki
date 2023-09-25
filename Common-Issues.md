## Deploy Distro Image
1. `gtk initialization failed`

When launching the qemu, no graphic pops up, the error shows `gtk initialization failed`.
This is likely due to the failure to enable X11 forward on your terminal. 

X11 tutorial for [Windows](https://superuser.com/questions/119792/how-to-use-x11-forwarding-with-putty), [Linux](https://unix.stackexchange.com/questions/12755/how-to-forward-x-over-ssh-to-run-graphics-applications-remotely), [MacOS](https://www.cyberciti.biz/faq/apple-osx-mountain-lion-mavericks-install-xquartz-server/).

This issue can also occur if your terminal does not support X11 forwarding.