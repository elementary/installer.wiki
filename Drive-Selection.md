We need to know where the install is going.

![screenshot](https://cdn-images-1.medium.com/1*t9Wk2yXQpkOTon2T-qBLPA.png)

For an mvp, we'll present a list of detected drives for the user to perform a clean install. This will initially only support erasing all data from a single drive, and will not support dual booting, custom partitioning, etc.

We should display each physical drive to the user, and if possible, use iconography according to the device type (external, SD card, HDD, SSD, etc.). The drives should be labeled with a human-readable name if present, otherwise some other unique identifier like a serial number. We should also display the detected size of the device to help with recall and association.

Invalid drives—i.e., [the boot drive](https://github.com/elementary/installer/issues/230) and [drives that are too small](https://github.com/elementary/installer/issues/180) for the install—should still be displayed (so it doesn't look like the device or installer is not detecting it), but should be disabled and sorted to the end of the list.

# Custom

After the initial Drive Selection view is implemented, a "Custom" option could be added that displays a partition selection view with all detected disks and partitions, and a combobox for `/`, `/home`, EFI, etc. Partitioning itself is **not** planned to be designed or implemented within the Installer UI, but could be achieved with an external tool launched by the installer from the Custom view.