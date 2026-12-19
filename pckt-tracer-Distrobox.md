# Install Distro Box

bash   
   sudo dnf install distrobox podman   
   distrobox create --name packettracer --image ubuntu:24.04   
   distrobox enter packettracer   
   distrobox create --name ubuntu24 --image ubuntu:24.04   
   distrobox enter ubuntu24    
bash
   

1. Download Cisco Packet Tracer

Download the Ubuntu 64-bit installer from Cisco Networking Academy:

CiscoPacketTracer_920_Ubuntu_64bit_3.deb

You downloaded it into:

bash

~/Downloads/Persepolis/Others/

2. Enter the Ubuntu Distrobox

From your Fedora terminal:

bash

distrobox enter ubuntu24

Your prompt should look similar to:

text

📦[tm323@ubuntu24 ~]$

3. Navigate to the installer directory

bash

cd ~/Downloads/Persepolis/Others/

If the file is stored elsewhere, navigate to its actual location.

4. Install Packet Tracer

Run:

bash

sudo apt update
sudo apt install ./CiscoPacketTracer_920_Ubuntu_64bit_3.deb

This installs Packet Tracer and its required dependencies.

During installation, you encountered:

text

gsettings: command not found

We addressed this in the next step.

5. Install missing system utilities

Run:

bash

sudo apt install libglib2.0-bin

This provides the missing gsettings utility.

6. Fix the AppImage FUSE dependency

Initially, launching Packet Tracer produced:

text

fuse: failed to exec fusermount: No such file or directory
Cannot mount AppImage

Install FUSE support:

bash

sudo apt install fuse libfuse2t64

Verify:

bash

which fusermount

Expected:

text

/usr/bin/fusermount

7. Install missing NSS library

The next launch produced:

text

error while loading shared libraries: libnss3.so

Fix:

bash

sudo apt install libnss3

8. Install missing PulseAudio library

The next error was:

text

error while loading shared libraries: libpulse.so.0

Fix:

bash

sudo apt install libpulse0

9. Launch Packet Tracer

Now run:

bash

packettracer

Alternatively:

bash

/opt/pt/packettracer.AppImage

Packet Tracer should launch.

Packet Tracer launched successfully10. Understand the D-Bus warnings

You encountered:

text

Failed to connect to the bus:
/run/dbus/system_bus_socket: No such file or directory

We checked the session bus:

bash

echo $DBUS_SESSION_BUS_ADDRESS

Output:

text

unix:path=/run/user/1000/bus

We checked the container:

bash

ls -l /run/dbus/

And Fedora host:

bash

ls -l /run/host/run/dbus/

The Fedora system bus was available, while the container did not expose it at the expected location.

These warnings did not prevent Packet Tracer from launching. We did not need to modify D-Bus configuration.

11. Troubleshoot browser launching

When clicking Login in Packet Tracer, the browser did not open.

We checked:

bash

which xdg-open
which x-www-browser
echo $BROWSER

We discovered:

text

/usr/local/bin/xdg-open

This is Distrobox's browser-forwarding wrapper.

We inspected it:

bash

cat /usr/local/bin/xdg-open

It uses host-spawn to forward commands from the container to Fedora.

12. Identify Fedora's default browser

Exit the container:

bash

exit

On Fedora, run:

bash

xdg-settings get default-web-browser

Our result was:

text

brave-browser.desktop

This confirmed Brave was the default browser.

13. Configure Brave browser integration

Enter Ubuntu again:

bash

distrobox enter ubuntu24

Set the browser environment variable:

bash

echo 'export BROWSER="distrobox-host-exec brave-browser"' >> ~/.bashrc

Apply the change:

bash

source ~/.bashrc

14. Test browser integration

Inside Ubuntu Distrobox:

bash

distrobox-host-exec brave-browser https://www.google.com

This forwards the command to Fedora, where Brave opens.

You can also test:

bash

xdg-open https://www.google.com

15. Launch Packet Tracer and log in

Finally:

bash

packettracer

Click Login and complete Cisco's user verification in Brave.

Complete installation commands (quick reference)

For future reference, these are the main installation commands in order.

bash


bash   
distrobox-export --app packettracer   
#Application packettracer successfully exported.   
#OK!   
#packettracer will appear in your applications list in a few seconds.   
bash   


# 1. Enter Ubuntu Distrobox
distrobox enter ubuntu24

# 2. Navigate to installer
cd ~/Downloads/Persepolis/Others/

# 3. Install Cisco Packet Tracer
sudo apt update
sudo apt install ./CiscoPacketTracer_920_Ubuntu_64bit_3.deb

# 4. Install missing dependencies
sudo apt install libglib2.0-bin
sudo apt install fuse libfuse2t64
sudo apt install libnss3
sudo apt install libpulse0

# 5. Configure Fedora Brave browser forwarding
echo 'export BROWSER="distrobox-host-exec brave-browser"' >> ~/.bashrc
source ~/.bashrc

# 6. Test browser
distrobox-host-exec brave-browser https://www.google.com

# 7. Launch Packet Tracer
packettracer


Final setup overview

Fedora Linux host

Running

Ubuntu 24.04 Distrobox

Cisco Packet Tracer 9.2.0

FUSE, NSS and PulseAudio dependencies

Distrobox host integration

Browser forwarding

Brave Browser on Fedora

Default browser

Important: Keep the Ubuntu Distrobox container. You do not need to reinstall Packet Tracer every time you use Fedora. Just enter the container and run packettracer.

You can also save this guide as your personal Packet Tracer installation documentation for future reference.
