## Sbleedy Installer

With `helpers/sbleedy_installer.sh` there is a shell script being provided to install everything needed to run the framework.
That includes the installation of Python2.7 and Python3.10 and the pip and virtualenv packages from both versions.
Then the git submodules and the dependencies for sbleedy are being installed in venv3 and the dependencies for the Sweyntooth exploits are being installed in venv2.
If everything worked, the script should end with this output:

![image](https://github.com/user-attachments/assets/c62346aa-99ec-4ae5-95e5-bdb3ea38f70b)

## Gatt Scanner & Enumerator

From the SbleedyGonzales main directory run `cd helpers/gatt` to switch to the gatt folder.

Scanning: `sudo go run scanner.go [-t 5 -r 50]`, optional flags for timeout (in seconds) and rssi threshold (only show devices with RSSI >= threshold)

Enumerate: `sudo go run enumerator.go -m AA:BB:CC:DD:EE:FF [-h 0x002A -d "Hello there!"]`, optional flags to write data to a gatt handle (a check will be performed to ensure that the handle supports write operations, the data should be passed as string, not hex)

## BlueShark - Bluetooth Low Energy Packet Sniffing and Analysis Tool

BlueShark can sniff BLE data using an nRF Sniffer or an HackRF and save it as a `.pcap` file for analysis in Wireshark.
The SnifferAPI for the nRF is being provided by [Nordic Semiconductor](https://www.nordicsemi.com/Products/Development-tools/nrf-sniffer-for-bluetooth-le/download).
The HackRF Sniffer is the [ice9-bluetooth-sniffer](https://github.com/mikeryan/ice9-bluetooth-sniffer) from Mike Ryan.

### Installation

#### nRF52840
Before using BlueShark, ensure you have flashed the nRF Sniffer firmware and set up Wireshark for BLE. Follow the instructions in this [manual](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fug_sniffer_ble%2FUG%2Fsniffer_ble%2Finstalling_sniffer.html&cp=11_5_2).

Dependencies: pyserial >= 3.5, psutil
```bash
pip install "pyserial>=3.5" psutil
```
#### HackRF One
Please follow the instructions on <https://github.com/mikeryan/ice9-bluetooth-sniffer>.
Install the required dependencies, clone the repository and follow the build instructions ('make install' is not necessary).
After the exe (ice9-bluetooth) is being compiled, copy it to helpers/blueshark.

### Usage

First move into the blueshark folder: `cd helpers/blueshark`
Then you can use blueshark by running: `python blueshark.py [arguments]`

#### General Options

**-hw [hardware]**
  - Specifies the hardware to use (nRF or hackRF)

**-l [filename]**
  - Specifies a filename for the capture. Captures are saved in `helpers/blueshark/logs`.
  - **Example**: `-l test` → saves the capture as `helpers/blueshark/logs/test.pcap`.

**-v**
  - Enable verbose mode to display all serial traffic. Default is off.

**-ws**
  - Open the capture file in Wireshark after sniffing is done (if Wireshark is installed and -l is provided).

#### nRF Options

**-t [target_mac]**
  - (optional) Specifies the device address to target.

#### HackRF Options

**-c [channel_freq]**
  - (required) Specifies the center frequency (in MHz).
  - The BLE spectrum extends from 2402 MHz to 2480 MHz. The main advertising channels are:
    - Channel 37: 2402 MHz
    - Channel 38: 2426 MHz
    - Channel 39: 2480 MHz

**-C [number_of_channels]**
  - (required) Specifies the number of channels to capture (must be >= 4 and divisible by 4).
