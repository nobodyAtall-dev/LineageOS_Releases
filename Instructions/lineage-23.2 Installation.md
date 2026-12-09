# Install LineageOS 23.2 from HyperOS 3

For the Redmi Note 17 5G (`mist`). Start on Latest HyperOS 3 Global `OS3.0.304.0.WPUMIXM` with an unlocked bootloader. **Back up your files. A clean install erases user data.**

1. Download `vendor_boot.img`, `recovery.img`, and either the Vanilla or GApps ZIP from the same [release](https://github.com/nobodyAtall-dev/LineageOS_Releases/releases).
2. Power off the phone, hold **Volume Down + Power** to enter Fastboot, and connect USB. Run:

   ```sh
   fastboot getvar product
   fastboot getvar current-slot
   fastboot getvar snapshot-update-status
   ```

   Confirm the product is `mist` and snapshot status is `none`. If an update is still merging, boot HyperOS and let it finish.

3. Start from **slot A**. If you are on slot B, switch only if slot A is bootable and has the matching HyperOS 3 firmware.

   ```sh
   fastboot set_active a
   fastboot getvar current-slot
   ```

4. With slot A confirmed, flash the images and boot into Lineage Recovery.

   ```sh
   fastboot flash vendor_boot_a vendor_boot.img
   fastboot flash recovery_a recovery.img
   fastboot reboot recovery
   ```

5. In recovery, select **Factory reset → Format data/factory reset**, then **Apply update → Apply from ADB**. Sideload your chosen ZIP. Replace `lineage-mist.zip` with its actual filename.

   ```sh
   adb sideload lineage-mist.zip
   ```

6. When recovery reports success, select **Reboot system now**. The installer selects **slot B** automatically. Keep the bootloader unlocked.

The slot A recovery → slot B sideload was tested on Mist. A clean install from stock using the final release images is pending verification.
