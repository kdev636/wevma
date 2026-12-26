# Fix a problem

## It does not start
- Wait for two failed starts in a row. [Recovery](recovery.md) then opens by itself.
- If the PC goes to a network start screen, put the hard drive above **Network** in the BIOS boot order.
- Turn Secure Boot off.
- If it stops on the start-up screen, note the line under the version. It says which step is stuck.

## Setup does not find the disk
Setup supports SATA (also in RAID mode), NVMe and IDE disks. The disk page names controllers that have no driver yet. Include that name if you open an issue.

## Part of the disk or memory is missing
Versions before 2.9.0 used about 3 GB of memory at most, and only part of a big disk. Upgrade, then see [Memory and big disks](install.md#memory-and-big-disks).

## The keyboard or mouse does not work
- Try another USB port.
- Restart from the setup disc and pick the menu line for keyboard or mouse problems. The menu shows for 3 seconds.
- Bluetooth keyboards do not work. Wireless ones with their own USB receiver should.

## No network
- Connect the cable to a LAN port on your **router**. WeVma OS cannot do the PPPoE login that some internet boxes, including some NBN connections, need.
- Open **Control Panel > Network**. It names the network adapter and says what it is waiting for.
- In Terminal, type `ipconfig /renew` to ask for a new address.
- Realtek (8139, 8101, 8168, 8169) and most Intel adapters have drivers. Broadcom, Atheros and 2.5 Gbit adapters do not yet.

## A web page looks wrong or stops
See [Web, YouTube and video](web-and-video.md).
