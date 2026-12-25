# Recovery and undoing an update

Recovery is a separate copy of WeVma OS that can repair the system. You need version 2.5.0 or newer.

![Recovery with its list of choices](../images/recovery.png)

## Open it
- It opens by itself after two failed starts in a row.
- Hold **Shift** while the PC starts, or **Esc** on a PC with UEFI.
- Or start from the setup disc and pick **Repair a computer that does not start**.
- Or open **Control Panel > System > Recovery**.

## What it can do
- **Repair** puts back the system files. Accounts and files stay. It needs no network.
- **Undo the last update** goes back to the version before.
- **Rebuild from WeVma.com** downloads fresh, signed system files.
- **Send an error report** shows the report first. You choose whether to send it or save it to a USB drive. [What it holds](https://wevma.com/privacy.html).
- **Safe start** leaves out the network, sound and USB drivers.
- **Erase and install again** removes everything. Use it last.

Recovery does not ask for a password, and the disk is not encrypted. Anyone at the PC can open it.

## After an update
WeVma OS asks if everything looks right. Choose **Keep this version** only if it does. Until then the older recovery copy is kept.
