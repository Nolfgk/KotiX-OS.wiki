Grub image showed during OS selection screen can be configured here:
`cat /usr/share/desktop-base/grub_background.sh`  - to see file content

<img width="731" height="101" alt="image" src="https://github.com/user-attachments/assets/57a129a9-606a-473b-b6a2-4d41168a6acc" />

`sudo nano /usr/share/desktop-base/grub_background.sh`  - to modify file content

Change "WALLPAPER" to path to your image. (I use png)

There are several places where it can be configured, refer to this guide if any issues:

[How to Change GRUB Splash Image, Background, Font Color on Your Linux](url)

After changes execute:
`sudo update-grub`

Restart and you will see your image on the grub screen.

<img width="1344" height="768" alt="kotix_dark" src="https://github.com/user-attachments/assets/ae6134e7-b868-4935-80ac-d68f0751ce39" />

<img width="1280" height="740" alt="image" src="https://github.com/user-attachments/assets/f0ee786a-ec5a-4dd0-8f4a-12b5cceabbab" />

