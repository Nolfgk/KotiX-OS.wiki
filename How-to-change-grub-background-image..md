<img width="600" height="350" alt="kotix_dark" src="https://github.com/user-attachments/assets/ae6134e7-b868-4935-80ac-d68f0751ce39" />

# Grub image showed during OS selection screen can be configured here:

`/usr/share/desktop-base/grub_background.sh`

`cat /usr/share/desktop-base/grub_background.sh`  - execute to see file content

`sudo nano /usr/share/desktop-base/grub_background.sh`  - to modify file content

Change "WALLPAPER" to path to your image.

`WALLPAPER=/usr/share/images/desktop-base/kotix_dark.png`

There are several places where it can be configured, refer to this guide if any issues:

[How to Change GRUB Splash Image, Background, Font Color on Your Linux](url)

After changes execute:
`sudo update-grub`

Restart and you will see your image on the grub screen.

<img width="1280" height="740" alt="image" src="https://github.com/user-attachments/assets/f0ee786a-ec5a-4dd0-8f4a-12b5cceabbab" />

