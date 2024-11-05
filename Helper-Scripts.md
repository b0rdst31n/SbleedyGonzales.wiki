### Gatt Scanner & Enumerator

From the SbleedyGonzales main directory run `cd helpers/gatt` to switch to the gatt folder.

Scanning: `sudo go run scanner.go [-t 5 -r 50]`, optional flags for timeout (in seconds) and rssi threshold (only show devices with RSSI >= threshold)

Enumerate: `sudo go run enumerator.go -m AA:BB:CC:DD:EE:FF [-h 0x002A -d "Hello there!"]`, optional flags to write data to a gatt handle (a check will be performed to ensure that the handle supports write operations, the data should be passed as string, not hex)