For CachyOS, I recommend using Ubuntu 24.04 inside Distrobox, just like we did on Fedora. This avoids installing Packet Tracer's Ubuntu dependencies directly into Arch-based CachyOS.

Here is the shortest practical installation procedure.

Cisco Packet Tracer 9.2 on CachyOS

1. Install Distrobox and Podman

On CachyOS terminal:

bash

sudo pacman -Syu distrobox podman

2. Create an Ubuntu 24.04 container

bash

distrobox create --name ubuntu24 --image ubuntu:24.04

Wait for the container to finish downloading and creating.

3. Enter Ubuntu

bash

distrobox enter ubuntu24

4. Install Packet Tracer dependencies

Inside Ubuntu:

bash

sudo apt update
sudo apt install -y fuse libfuse2t64 libglib2.0-bin libnss3 libpulse0

5. Install Packet Tracer

Download the Cisco Ubuntu .deb installer from Cisco Networking Academy.

Assuming it is in your Downloads folder:

bash

sudo apt install ~/Downloads/CiscoPacketTracer_920_Ubuntu_64bit_3.deb

If the installer is stored in a different location, adjust the path.

6. Launch Packet Tracer

bash

packettracer

That's it!

7. Add Packet Tracer to the CachyOS application menu

First, check whether Cisco installed a desktop entry:

bash

find /usr/share/applications /opt/pt -iname '*.desktop'

If no Packet Tracer entry exists, create one inside Ubuntu:

bash

sudo nano /usr/share/applications/cisco-packet-tracer.desktop

Paste:

ini

[Desktop Entry]
Version=1.0
Type=Application
Name=Cisco Packet Tracer
Comment=Network Simulator
Exec=packettracer
Icon=network-workgroup
Terminal=false
Categories=Education;Network;

Save and export it:

bash

distrobox-export --app cisco-packet-tracer

The exported launcher should appear in CachyOS's application menu.

distrobox.it

+1

8. Browser integration

If CachyOS uses Brave, check the host default browser:

bash

xdg-settings get default-web-browser

Inside Ubuntu, configure browser forwarding:

bash

echo 'export BROWSER="distrobox-host-exec brave-browser"' >> ~/.bashrc
source ~/.bashrc

Test:

bash

distrobox-host-exec xdg-open https://www.google.com

If you use Firefox instead, replace brave-browser with firefox.

Quick reference

Task | Command
Create container | distrobox create --name ubuntu24 --image ubuntu:24.04
Enter container | distrobox enter ubuntu24
Install dependencies | sudo apt install fuse libfuse2t64 libglib2.0-bin libnss3 libpulse0
Install Packet Tracer | sudo apt install ~/Downloads/CiscoPacketTracer_920_Ubuntu_64bit_3.deb
Launch | packettracer
Export app | distrobox-export --app cisco-packet-tracer

Useful documentation: Distrobox official documentation (https://distrobox.it/?utm_source=chatgpt.com).

My recommendation: Keep one Ubuntu 24.04 container dedicated to Packet Tracer. You only need to create and configure it once; future launches are simply packettracer or the application-menu shortcut.
