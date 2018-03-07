We need to know where the install is going.

![screenshot](https://cdn-images-1.medium.com/1*t9Wk2yXQpkOTon2T-qBLPA.png)

For an mvp, we'll present a list of detected drives for the user to perform a clean install. This will initially only support erasing all data from a single drive, and will not support dual booting, custom partitioning, etc.

# Custom

After the initial Drive Selection view is implemented, a "Custom" option could be added that displays a partition selection view with all detected disks and partitions, and a combobox for `/`, `/home`, EFI, etc. Partitioning itself is **not** planned to be designed or implemented within the Installer UI, but could be achieved with an external tool launched by the installer from the Custom view.