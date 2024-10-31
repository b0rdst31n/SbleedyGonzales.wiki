```bash
name: "nRF52840"
description: "Nordic nRF52840 Dongle"
needs_setup_verification: true
firmware:
  - "Sweyntooth": "sweyntooth_nRF52840_firmware.zip"
  - "Sniffer": "sniffer_nRF52840_4.1.1.zip"
```

Fields:
- **name** [str, required]: the name of the hardware, should be one coherent string
- **description** [str, can be ""]: additional information about the hardware
- **needs_setup_verification** [bool, required]: specifies if the hardware needs to be verified or selected by the user
- **firmware**: list the available firmware for the hardware, if it is flashable. The firmware file should be in hardware/firmware. When running "sbleedy -fhw hw_name", the available firmware is listed by name (e.g. Sweyntooth, Sniffer) for the user to choose from. Add your flashing script to helpers/, then adapt the flash_hardware method in sbleedyCLI/engines/hardwareEngine.