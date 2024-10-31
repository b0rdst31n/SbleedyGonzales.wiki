To add a hardware profile to SbleedyGonzales, you have to do the following:
1. Add a yaml file like this to the hardware folder:

```bash
name: "nRF52840"
description: "Nordic nRF52840 Dongle"
needs_setup_verification: true
firmware:
  - "Sweyntooth": "sweyntooth_nRF52840_firmware.zip"
  - "Sniffer": "sniffer_nRF52840_4.1.1.zip"
```
All parameters and their available options are explained on the wiki page [[Hardware-YAML]].

2. Verify that the yaml file can be read correctly by executing "sbleedy -chw”. The newly added hardware should now be listed.
