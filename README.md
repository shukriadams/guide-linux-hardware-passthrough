# Hardware passthrough from Linux host

WORK IN PROGRESS

This guides explains how to setup a Linux machine to host one or more Windows guests using hardware passthrough. Passthrough gives the guest systems direct access 
to hardware via the motherboard, providing better performance than were they to    Hardware passthrough with disks allows you to transplant
an existing bootable Windows or Linux disk into your host system and run it as a guest. These disks can be removed and run independently again, or even set to be the primary 
boot disk on your host system via the BIOS. This gives you a great deal of flexibility for experimenting with virtualization and system consolidation without overcommitting.

## A very brief history of hardware passhthrough

If you tried running a Windows guest with GPU passthrough on Linux before, you will likely remember that it was a cumbersome and uncertain process, requiring lots tinkering on the host system, and then struggling with GPU drivers, particularly those from NVidia. Well, times have changed, and it is now easier than ever to get this to work reliably. The Linux kernel now has built-in support, and Nvidia have officially blessed driver use in VMs. 

## Distro

This guide assumes you're running Ubuntu 20.04 as your host system. You will likely be able to use this guide on other recent Debian-based systems. Note that

## Hardware

There are some mandatory requirements and caveats. This is 

1 - You need a motherboard that supports IOMMU (most modern motherboards do), and has this enabled. 
2 - You need two dedicated GPUs. The GPU in your main system slot will always go to the host, and remaining can go to guests. Do not attempt this with integrated GPUs.
3 - The way your motherboard groups devices will determine if this works or not. Devices are grouped by IOMMU group, and all devices in a group must be passed through to the guest. Grouping is based on PCI slot. If you're unlucky and a given PCI slot shares an IOMMU group with a device the host needs, you will need to move the guest GPU to another PCI slot. Just because you have X number of PCI slots on a motherboard, doesn't mean you'll be able to use X-1 for guests.

## IOMMU Setup

On your host system install all required apps with

    sudo apt install qemu-kvm qemu-utils libvirt-daemon-system libvirt-clients bridge-utils virt-manager ovmf -y

To pass through a GPU, you need to tell the host OS to not bind that device, so it's available to be bound to the guest. Bind ignores are done by device ID. To get the ID of the GPU you want to use for your guest use

    sudo lspci -nnk

This returns every device in your system. Look for `VGA` and the model of the intended GPU. Modern GPUs have both video and audio devices, you shouldd get IDs for both. IDs are represented like `[10de:1b06]`, the text between the brackets is what you're looking for. Video and audio devices also run in sequence with each other. 
    41:00

You can make listing a bit easier by filtering by GPU chipset manufacturer, f.ex

    sudo lspci -nnk | grep NVIDIA

or 

    sudo lspci -nnk | grep AMD


Once you have the video and audio device IDs modify your grub with

    sudo nano /etc/default/grub

The grub loads Linux, you can edit it to pass cofig to Linux before it starts. Look for the grub config line that starts with

    GRUB_CMDLINE_LINUX_DEFAULT=

On AMD systems edit it to look like

    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash iommu=1 amd_iommu=on vfio_pci.ids=10de:128b,10de:0e0f vfio_iommu_type1.allow_unsafe_interrupts=1"

On Intel you should have

    GRUB_CMDLINE_LINUX_DEFAULT="quiet splash iommu=1 intel_iommu=on vfio_pci.ids=10de:128b,10de:0e0f vfio_iommu_type1.allow_unsafe_interrupts=1"

Replace the comma-separated IDs in

    vfio_pci.ids=10de:128b,10de:0e0f

with the IDs you got for your GPU's video and audio devices.

If your grub is extremely slow to edit, you might be running in too high a resolution, you can force grub to a lower res by adding the optional line

    GRUB_GFXMODE=1280x1024x32,auto

Save andd exit. Rebuild grub with

    sudo update-grub

Then reboot your system. Once your system is up again confirm that IOMMU is working with 

    dmesg | grep AMD-Vi

which should report a bunch of IOMMU things. Confirm that the device has been successfully assigned to vfio with 

    sudo lspci -nnk
    
this should list the `kernel driver` in use for that device as `vcio-pci`. Also ensure that the device you are passing through is in its own iommu group

    find /sys/kernel/iommu_groups/ -type l

This list devices by their [FIRST] ID, set realmlist  192.168.1.222

If there are other devices in that group, move the devices to another PCI slot, or assign them to vfio as well. If you can't, your motherboard unfortunately won't support passthrough and you'll need to try on another motherboard. If you made it this far without any problems, you have completed the hardware setup part of this exercise.

## Guest setup

My preferred method for setting up guest Windows is to instatll them natively on a disk, and once installed, transplant that disk to the linux host. This avoids all the inherant mess that comes with bootloaders, dual booting etc. 
- Install your Windows ISO to a bootable USB key using Rufus etc
- Remove ALL disks from a machine, except the one you want to install Windows on, set your USB key to be the boot device.
- boot from USB, install normally, let windows think it's the only OS on the machine. 
- Reconnect all linux disks to machine and set your linux master disk to be the primary boot device via your system bios.

Back in Ubuntu

- Open Virtual Machine Manager (virtman) on your ubuntu desktop
- create vm ("New virtual machine" in "file" menu".
- Select "import existing disk image" under the sources for operating system
- for storage, point to the ENTIRE disk to pass through, ex `/dev/sdb`. 

  Find your devices with 
        
        lsblk

  It's far better to use a fixed id that never changes though, such as `/dev/disk/by-id/<your-disk-id-here>`. You can get the fixed disk id by querying its device name

        udevadm info /dev/sda

  this will normally return two id's per device, either of them is good, one of them normally includes the device manufacturers name, i prefer this as its easier to physicall identify later

- choose Windows 10 as OS (check allow end-of-life OSes).
- Allocate some memory and cpus, these can always be changed later so they're not important.
- Give your machine a name (can aslo be changed later), ensure that Customize before install is checked, network selection will be done later. click "finish".

under machine details under "hypervisor details"
- chipset must be q35
- firmware must be uefi, OVMF_CODE.fd

Under CPUs 

Set "current allocation" to the number of threads the guest will have. To give it 8 cores, set this to 16.

uncheck "copy host CPU config" and in the "Model" textbox/dropdown that becomes available type in "host-passthrough". This option is not available in the list, you have to type it in yourself.

Select "Manually set CPU topology" and configure how many cores/threads you want to pass though. This can be a bit tricky, the logical host cpus field at the top 
of the CPU config list is actually threads from the host.

Sockets is 1.
Cores is the nr of cores that will appear in the guest, and is normally half the nr of threads passed in from host.
Threads is the number of threads per core, and is normally 2. So guest cores x guest threads = nr of logical host cpus.

If you get this section wrong, your guest will default to running a single thread. Windows can still work like this, it will just lock up every few seconds, and in the guess system's 
Task manager you'll notice that it can't display more than a single core.

To pass through GPUs and USB devices, click

"add hardware", for GPUs/audio click "pci host device", the GPU you blocked in GRUB should be available here as both a video and audio device, add BOTH, one at a time.

USB devices should appear under "USB host devices" and should be plug-and-play, both from host and to guest. That is to say, you can allocate them to the guest
after starting it. 

When done, Click the "begin installation" button at the top of the dialog, this will create your VM, and takes a few seconds only.

Your VM should boot automatically, and you'll find yourself back in the Windows machine your installed on the disk you passed through.  You should see your Nvidia GPU passed through, and if you look for it under device maanger, it will still list "error 43", 
just install modern drivers and it should appear as a functional device.

## Changing primary video device.

To use the GPU as your primary device, shut down your guest and under its hardware config, edit "Video QXL" and under model set  

## How to get into VM?

Figuring out how to get into a guest can be a bit tricky.
Use RDP. I don't use LookingGlass as the project does not prebuild Linux binaries for the guest system, I refuse to bloat my host with SDKs and build tools required for this.

## Networking

see https://www.cyberciti.biz/faq/how-to-add-network-bridge-with-nmcli-networkmanager-on-linux/

to get the vm online you'll need a bridge connection, this connection lets you piggy back onto the connection of a host connection.

Get a list of active connections with 

    nmcli connection show --active 

This should return "wired connection 1" and probably a few more. QEMU normally already installs a vbri0 or similarly-named connected, you can't use that. Note the device name `enp8s0` or `eth0` etc, this is needed.

Create a bridge called `br0` with

    sudo nmcli con add ifname br0 type bridge con-name br0

Then bind it your device with

    sudo nmcli con add type bridge-slave ifname enp8s0 master br0

confirm with

    nmcli connection show
    
you should get something like

    br0                  ee05dabb-cd7d-4b9c-ba9b-7012b10cb47e  bridge    br0    
    bridge-slave-enp8s0  3be4dd44-46a1-43c3-a00f-4e0154baad24  ethernet  enp8s0 
    vnet0                c4a1b159-9e32-4ebf-ac1d-a604742fc3f9  tun       vnet0  
    Wired connection 1   ed78e1ad-43a4-3486-b944-77b0ec9fb432  ethernet  --     
    Wired connection 2   9b2c4b07-94cf-3dbe-a066-4cf65d3b4013  ethernet  --   
    
    
disable wired connection 1 - warning, this will take you offline

    sudo nmcli con down "Wired connection 1"
    
and replace it by bringing your bridge online

    sudo nmcli con up br0
    
To add your bridge to QEMU use

    nano /tmp/br0.xml

add this text to it

    <network>
      <name>br0</name>
      <forward mode="bridge"/>
      <bridge name="br0" />
    </network>

then run the following to add bridge 

    virsh net-define /tmp/br0.xml
    virsh net-start br0
    virsh net-autostart br0
    virsh net-list --all
    
You should now see `br0` as a network option on your VM's nic - point to that. When you start your guest, VMM will likely not show an IP, you need to console into your VM and ipconfig to get its IP. Ideally, get the MAC nr as well and make them static.

Sometimes you need to remove a device and start again, try

    sudo nmcli connection delete <guid>

## Creature comforts

It's often useful to start a guest VM automatically when the host machine starts. To do this, go into your guest details, and under "boot options" check autostart.
You can pass in multiple disks to a guest. Once again, all these disks can be reused in a native Windows machine should you decide to go back to Windows as your primary boot OS.

## Experience

I have run the above setup at work for a month, and here are my takeaways from it.
- My Windows guest crashed twice in that month reporting hardware errors, once serious enough that I had to restart it from the host. Overall, I find the setup to be solid and reliable. 
- My main Windows guest boots automatically when my host starts, which adds a good minute to my initial boot time, but after that Windows restarts are blazing fast. One of my biggest worries with this was that I'd constantly be in VFIO troubleshooting mode, but once I set this up, it just works. My Windows machine boots up automatically and reliably, and I can get on with regular work on it. 
- I've remoted in frequently (daily) to my Windows guest while working from home.
- Passed through USB devices perform as if native.
- Having to manage USB devices is by far the most tedious part, but this happens only when swapping.
- I use my host machine for active developing, and this sometimes means I have to reboot it, which means I have to reboot all guests too. Oh well.

All in all, this technology has definitely reached a level of polish where I'm willing to use it full time for home and office. It hasn't impeded my productivity at all, and I've managed to condense 4 hardware boxes into one.
