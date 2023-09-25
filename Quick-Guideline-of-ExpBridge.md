# ExpBridge

ExpBridge is a research project that aims to adapt Linux upstream PoCs to downstream distributions.


1. [Install Instructions](#install_inst)
2. [Deploy Distro Image](#deploy_image)
3. [Plugins](#plugins)
4. [Run ExpBridge](#run)
5. [API Reference](#api_refer)
6. [Common Issues](#comm_issues)





## Install Instructions
<a name="install_inst"></a>

**Note**: ExpBridge was only tested on Ubuntu 18.04, but supposed to fit other version.

##### Warm up

```bash
sudo apt-get update
sudo apt-get -y install git python3 python3-pip python3-venv sudo
git clone --recurse-submodules https://github.com/plummm/ExpBridge.git
cd expbridge/
python3 -m venv venv
. venv/bin/activate
python3 -m pip install --upgrade pip
pip3 install -r requirements.txt
```

##### Install required packages and compile essential tools

<a name="install_requirements"></a>

```bash
python3 expbridge build --all
```

## Deploy Distro Image
<a name="deploy_image"></a>

ExpBridge provides automated scripts for building Ubuntu, Debian, Fedora and Suse images. These scripts would work for most versions, but sometime it might encounter several corner issues (e.g., source 404). We documented most corner isses in case you have found them.

### Ubuntu

1. **Download a appropriate Ubuntu ISO**

To test the latest Ubuntu release, download the image at Ubuntu [offical site](https://ubuntu.com/download/server). If you want to test old Ubuntu releases, you will find most old releases at [here](https://old-releases.ubuntu.com/releases/).

> Using sever version instead of desktop version for a better headless access experience.

2. **Install kernel in a qemu image**

>If you plan to build the image on a headless machine, please make sure your terminal support X11 forwarding.
```
qemu-img create -f qcow2 ubuntu-20.04.img 70G

qemu-system-x86_64 -hda ubuntu-20.04.img -boot d -cdrom ubuntu-20.04-server.iso -m 4G -enable-kvm
```




