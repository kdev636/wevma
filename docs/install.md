# Install or upgrade

Get the setup disc from [wevma.com/download.html](https://wevma.com/download.html). The same page has the steps for a virtual machine, which is the safest way to try WeVma OS.

![The first page of setup, with Install now and Try it without installing](../images/setup.png)

## On a real PC

1. Write the `.iso` file to a USB stick or DVD with a disc image writer. This erases the stick.
2. Start the PC from it. You may need the PC's boot menu, and Secure Boot must be off.
3. Choose one:
   - **Try it without installing** changes nothing on the disk.
   - **Install now**, then **Upgrade**, keeps the accounts and files of an older WeVma OS.
   - **Install now**, then **Clean install**, erases the whole disk.
4. Take out the stick or DVD when the PC restarts, then make your account.

Setup works without a mouse: arrows or Tab to move, Space to tick, Enter to continue, Esc to go back.

## GPT or MBR

Tick **Use GPT partitions** on the disk page if you want GPT. It is ticked already when the PC started in UEFI mode. It applies only to a clean install.

## Memory and big disks

From version 2.9.0:

- WeVma OS uses all the memory in the PC. Older versions used about 3 GB at most.
- A drive can be up to 2 TB. On a bigger disk, a clean install makes more than one drive.
- If an older version left part of the disk unused, open **Disk Properties** from the Start menu and click **Make a drive...**. Your files stay where they are.

## Limits

- One file can be up to 4 GB.
- WeVma OS cannot be installed on a disk with 4 KB sectors. Such disks work for files.

- WeVma OS cannot be installed on a USB drive. USB drives work for files.
- A PC can start from an NVMe disk only if its BIOS supports that.
- There is no Wi-Fi. Use a network cable.
