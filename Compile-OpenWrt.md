Instructions on how to create the compile environment on ubuntu 64bits machine and Compile OpenWrt for Kimax U35WF

Pre-requisites
------
+ Debian or Ubuntu Machine

### Create an LXC container ###
Create a dev environment using an LXC container with Debian:

```bash
sudo lxc-create -t debian -n openwrt
sudo lxc-stop -n openwrt --kill
sudo chroot /var/lib/lxc/openwrt/rootfs
apt-get update
apt-get install sysvinit-core curl nano
exit
echo "lxc.aa_profile = unconfined" | sudo tee -a /var/lib/lxc/openwrt/config
```

To run some command you can do:
```bash
sudo lxc-start -d -n openwrt
sudo lxc-attach -n openwrt -- apt-get update
```

To have a full terminal you can do (user root password root):
```bash
sudo lxc-start -d -n openwrt
sudo lxc-console -n openwrt -t 1
```
### Prepare the LXC container ###
Make some adjustments inside LXC container
```bash
nano /etc/apt/sources.list
deb [arch=amd64] http://http.debian.net/debian          jessie         main contrib non-free
deb [arch=amd64] http://http.debian.net/debian          unstable         main contrib non-free
deb [arch=amd64] http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://ftp.br.debian.org/debian/ jessie main contrib non-free
deb-src http://ftp.br.debian.org/debian/ unstable main contrib non-free
```

```bash
nano /etc/apt/preferences.d/main
Package: * 
Pin: release a=stable 
Pin-Priority: 900

Package: *
Pin: release a=jessie
Pin-Priority: 600

Package: * 
Pin: release a=unstable 
Pin-Priority: 100
```

```bash
nano /etc/apt/apt.conf.d/70debconf
// Pre-configure all packages with debconf before they are installed.
// If you don't like it, comment it out.
DPkg::Pre-Install-Pkgs {"/usr/sbin/dpkg-preconfigure --apt || true";};
APT::Default-Release "jessie";
```

```bash
apt-get update 
apt-get install build-essential libncurses5-dev gawk git subversion libssl-dev gettext unzip zlib1g-dev file python wget
#apt-get install gcc-multilib flex git-core 
```

Compiling from OpenWrt sources
------


### Get the sources ###


```bash
mkdir ~/chaos_calmer; cd ~/chaos_calmer
git clone -b chaos_calmer --single-branch https://github.com/arvati/openwrt-U35WF.git
mkdir ~/trunk; cd ~/trunk
git clone -b master --single-branch https://github.com/arvati/openwrt-U35WF.git
cd ~/
# to update again from repo use this command
cd ~/chaos_calmer/openwrt-U35WF
git pull
cd ~/trunk/openwrt-U35WF
git pull
```


### Get package sources ###

```bash
./scripts/feeds update -a
./scripts/feeds install -a
```

### Config you compilation ###

run make menuconfig and set "Target System", "Subtarget", "Target Profile";
```bash
cp diffconfig .config # write changes to .config
make defconfig # expand to full config
make menuconfig
make prereq
```
run make defconfig;
```bash
./scripts/diffconfig.sh > diffconfig
```

### Run you compilation ###

run make V=s (build OpenWRT with console logging, you will look where build failed.).
```bash
make dirclean
unset SED
make -j 2 V=s 2>&1 | tee build.log | grep -i error
```

### Upload changes ###
Cheat codes to upload changes to github again
```bash
git add .
git commit 
git push
```

### Reference ###
https://wiki.openwrt.org/doc/howto/build