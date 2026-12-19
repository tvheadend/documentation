# Proxmox

Tvheadend can be installed either as a Linux GuestOS Virtual Machine (VM) or an LXC Container. The TV tuner card must be passed through to the VM/Container.

## Virtual Machine

* Host OS: Proxmox 8.3.1
* Guest OS: Debian 12.8 (bookworm) amd64

{% hint style="info" %}
The TV tuner card device is passed through from the Host OS to Guest OS using PCI or USB pass-through. Installation of the tuner is done in the Guest OS Virtual Machine.
{% endhint %}

1. Install Debian as a VM with at least the minimum requirements. Server installations without a desktop environment are recommended to minimise resource usage.
2. Update Debian to the latest package versions:

```sh
# apt update
# apt upgrade
```

3. Install the curl package to allow set-up of the apt repository:

```bash
# apt install curl
```

4. Install the Cloudsmith apt repository for .deb packages:

```bash
# curl -1sLf 'https://dl.cloudsmith.io/public/tvheadend/tvheadend/setup.deb.sh' | sudo -E bash
```

5. Update the package list:

<pre class="language-bash"><code class="lang-bash"><strong># apt update
</strong></code></pre>

6. Install Tvheadend:

```bash
# apt install tvheadend
```

7. Configure TV tuner hardware pass-through to the Guest OS VM. This can be done through the Proxmox web interface.
8. Install the TV tuner on the Guest OS VM.
9. Access the Tvheadend web interface at https://\<yourtvhserverip>:9981
10. Continue with Setup/Configuration (in next section)

## LXC Container

* Host OS: Proxmox 8.3.1
* Guest OS Container Template: Debian 12 Standard (12.2-1-amd64)

{% hint style="info" %}
The TV tuner is first installed on the Host OS (Proxmox) then passed-through to the LXC Container. The pass-through must be the device in /dev/dvb/adapter0/\<files> not /dev/usb or /dev/pci as the Container does not have the kernel modules to install the device.
{% endhint %}

1. Set up an LXC Container with at least the minimum requirements. The Debian 12 Standard LXC template can be downloaded from the Proxmox web GUI.
2. Update Debian packages to latest version. Proxmox templates are often outdated so lots of the packages will be updated:

```bash
# apt update
# apt upgrade
```

3. Install curl to allow setup of the apt repository:

```bash
# apt install curl
```

4. Install the Cloudsmith repository for .deb packages:

```bash
# curl -1sLf 'https://dl.cloudsmith.io/public/tvheadend/tvheadend/setup.deb.sh' | sudo -E bash
```

5. Update the package list:

<pre class="language-bash"><code class="lang-bash"><strong># apt update
</strong></code></pre>

6. Install Tvheadend:

```bash
 # apt install tvheadend
```

7. Configure the TV tuner pass-through to the Guest OS VM:\
   \
   From the web GUI, navigate to Container > Resources > Add > Pass through > Add devices\
   \
   /dev/dvb/adapter0/demux0\
   /dev/dvb/adapter0/dvr0\
   /dev/dvb/adapter0/frontend0\
   /dev/dvb/adapter0/net0\
   \
   Or manually edit the container config located at  `/etc/pve/lxc/<containerid>.conf` to add the following lines:\
   &#x20;\
   /dev/dvb/adapter0/demux0,gid=44,uid=0\
   /dev/dvb/adapter0/dvr0,gid=44,uid=0\
   /dev/dvb/adapter0/frontend0,gid=44,uid=0\
   /dev/dvb/adapter0/net0,gid=44,uid=0<br>
8. Restart LXC container
9. Access the Tvheadend web configuration interface at https://\<yourtvhserverip>:9981
10. Continue with Setup/Configuration (in next section)
