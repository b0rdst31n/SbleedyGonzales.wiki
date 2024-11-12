There is a shellscript provided that installs Python3.10 and Python2.7, creates virtual environments for both versions and installs the required submodules and pip packages. After the install you should be able to activate the venv for Python3.10 and run the CLI tool. This script depends on apt (used by Debian-based Linux operating systems) and an available Python2.7 distribution (which isn't supported in Debian > 12).

There is also a container image being provided, which you can run with tools like Podman or Docker. Please note that the sbleedy CLI tool relies on connected USB hardware, so you should be able to pass the devices through (e.g. with `podman run --device /dev/ttyACM0 <image>`). Please refer to the section "Windows: using a container" for more instructions. 
> ⚠️ Attention: when you are using Windows and your PC is routing all traffic through a Proxy / Firewall, trying to pass the USB devices to a container is an uphill battle (because of reasons like blocked tcp connections). In this case it may be easier to use a VM and either run the container in there or run the install script in there. But whether Linux or Windows, if your proxy requires a certificate, some additional work will be necessary.

<details>
  <summary>Using the container image (without a VM)</summary>

  - Install a container tool of your choice (Docker, Podman, ...)
  - ⚠️ When behind a Proxy: you may have to add the certificate to the container machine, please refer to the documentation of the tool you chose (e.g. [this](https://podman-desktop.io/docs/podman/adding-certificates-to-a-podman-machine) for Podman)
  - Get the container image from the Github registry [WILL BE PROVIDED]
  - ⚠️ When using Windows: follow [these instructions](https://learn.microsoft.com/en-us/windows/wsl/connect-usb#attach-a-usb-device) to attach the connected USB devices to the container using usbipd and wsl
  - Run the container with a bash as entrypoint and pass the connected hardware (e.g. with `podman run --device /dev/ttyACM0 <image>`)
  - Activate the venv3 (`source venv3/bin/activate`)
  - Test the installation of the CLI tool by running `sbleedy -h #should print usage info`
  - Test the connected hardware by running `hciconfig` and `lsusb` and confirm that your connected devices are found

</details>

<details>
  <summary>Using a VM and the container</summary>

  - Install a virtual machine of your choice (e.g. VirtualBox)
  - Download a pre-build VM for your machine (e.g. [Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines))
  - ⚠️ When behind a Proxy: configure the VM to use the certificate by copying the certificate as root to /usr/local/share/ca-certificates, then update the settings with `sudo update-ca-certificates --verbose`  
  - Install a container tool of your choice (Docker, Podman, ...)
  - Get the container image from the Github registry [WILL BE PROVIDED]
  - Run the container with a bash as entrypoint and pass the connected hardware (e.g. with `podman run --device /dev/ttyACM0 <image>`)
  - Activate the venv3 (`source venv3/bin/activate`)
  - Test the installation of the CLI tool by running `sbleedy -h #should print usage info`
  - Test the connected hardware by running `hciconfig` and `lsusb` and confirm that your connected devices are found
</details>

<details>
  <summary>Using a VM and the shell script</summary>

  - Install a virtual machine of your choice (e.g. VirtualBox)
  - Download a pre-build VM for your machine (e.g. [Kali Linux](https://www.kali.org/get-kali/#kali-virtual-machines))
  - ⚠️ When behind a Proxy: configure the VM to use the certificate by copying the certificate as root to /usr/local/share/ca-certificates, then update the settings with `sudo update-ca-certificates --verbose`  
  - Clone the repository: `git clone https://github.com/b0rdst31n/SbleedyGonzales.git --recurse-submodules`
  - Run the shell script to get both python versions and their corresponding virtualenv versions, create a venv3 and venv2 and install the necessary dependencies and submodules in both venvs: `cd SbleedyGonzales && helpers/sbleedy_installer.sh`
  - ⚠️ When you chose a Linux distribution that doesn't use apt (non-Debian systems) or can't find an available Python2.7 package to install, you have to edit the script to use available resources. Please don't change the name of the venv2 or you'll have to adapt the variable VENV2_PATH in sbleedyCLI/constants.py
  - Check the installation by activating the venv3 with `source venv3/bin/activate` and then run `sbleedy -h #should print usage info`. Maybe you have to run `pip install .` again after activating the venv3.
 
</details>