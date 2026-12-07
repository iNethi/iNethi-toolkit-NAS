# iNethi-toolkit-NAS does the following
* Intercept subscriber traffic between the Open5GS tunnel interface _(ogstun)_ and WAN interface.
* Sends RADIUS Auth requests using the IP Address of the subscriber as the username to a RADIUS server.
   * On RADIUS ****Access-Accept**** it will allow the traffic to flow between the subscriber and the WAN interface.
   * On RADIUS ****Access-Reject**** it will redirect HTTP and HTTPS traffic to a UAM server that will display an info page while blocking everything except DNS traffic.
* The system can enforce the following restrictions based on the RADIUS reply attributes.
   * ****Time Cap**** - Limit the time the subscriber will have Internet access.
   * ****Data Cap**** - Limit the amount of Internet data the subscriber can use.
   * ****Bandwidth**** - Limit the upload and download speed of a subscriber.
* The system supports RADIUS accounting to keep track of the subscriber's data usage.
* Accounting Interim updates are supported which allows for graphing a subscriber's usage over time.
* The system supports RADIUS COA/POD that allows for the RADIUS server to terminate an active session.

# iNethi-toolkit-NAS install instructions
(**with** iNethi Toolkit Installer)

* The iNethi Toolkit NAS is one component of the iNethi platform.
* It does not work in isolation but as a compliment to Open5GS.
* The iNethi Toolkit Installer is the **preferred way of installing** both Open5GS and the iNethi Toolkit NAS.
* You are thus advised to visit the [iNethi Toolkit Installer Wiki](https://github.com/iNethi/iNethi-toolkit-installer/wiki) as a starting point. 
* There are also dedicated pages on the iNethi Toolkit NAS:
  
| Topic  |
| ------------- |
| [Available in installer](https://github.com/iNethi/iNethi-toolkit-installer/wiki/Overview-Developer-Notes) |
| [RADIUSdesk and iNethi Toolkit NAS](https://github.com/iNethi/iNethi-toolkit-installer/wiki/RADIUSdesk-Open5GSNAS) |

--------

# iNethi-toolkit-NAS install instructions
(**without** iNethi Toolkit Installer)
## Prerequisites
* Ubuntu 26.04 machine with an existing Open5GS installation
* SSH or terminal access through a user with sudo rights.

## Required software packages
* Install the following packages
 
```
sudo apt update
sudo apt-get -y install conntrack python3-pyrad python3-flask nfacct ipset git 
```
## Add a dedicated user
* We will use a dedicated user to run some of the iNethi-toolkit-NAS programs
```
sudo useradd -r -s /usr/sbin/nologin captive-portal
```
## Clone reposotory
* Clone the iNethi-toolkit-NAS repository somewhere on the Open5GS server.
```
git clone https://github.com/iNethi/iNethi-toolkit-NAS.git
```

## Copy files and folders to final destinations
* Copy the **captive-portal** folder to the **/opt** folder:
```
sudo cp -R ./iNethi-toolkit-NAS/captive-portal /opt
sudo chown -R captive-portal:captive-portal /opt/captive-portal
```
* Copy the sample config files to the **/etc/captive-portal** folder
```
sudo mkdir /opt/captive-portal
sudo cp /opt/captive-portal/setup/etc/captive-portal/* /etc/captive-portal/
sudo chown -R root:captive-portal /etc/captive-portal
```
* Copy the startup files to the **/etc/systemd/system** folder
```
sudo cp  /opt/captive-portal/setup/etc/systemd/system/* /etc/systemd/system/
```
* Enable the various startup services
```
sudo systemctl daemon-reload
sudo systemctl enable accounting-updates.service
sudo systemctl enable captive-portal.service
sudo systemctl enable pod-server.service
sudo systemctl enable uam-server.service
```

## Persistent directories
* Create the following persistent directories
```
# Create persistent state directory
sudo mkdir -p /var/lib/captive-portal/re-auth
sudo chown captive-portal:captive-portal /var/lib/captive-portal/re-auth

# Create log directory
sudo mkdir -p /var/log/captive-portal
sudo chown captive-portal:captive-portal /var/log/captive-portal
```

* Your iNethi-toolkit-NAS installation is now complete. Please consult the Repo's Wiki for further instructions.

# Documentation
* There is a dedicated wiki here: https://github.com/iNethi/iNethi-toolkit-NAS/wiki
