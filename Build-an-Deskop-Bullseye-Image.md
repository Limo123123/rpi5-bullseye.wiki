# Note
This Version is currently in Developing and not Production Ready!
I expect that nothing will work!

# Build the Image

1. flash the Desktop Bullseye iamge to an SD-Card

2. Insert the SD-Card in your **Pi 4**

3. Open the Terminal and update the System
```
sudo apt update && sudo apt upgrade -y
```

> Make sure you have an Internet Connection!

4. Update the Kernel to the 6.y.y Branch
```
sudo rpi-update
```
> Enter y to confirm it

5. Comment the Mesa vc4, v3d Initalizing Line in Config.txt
```
curl -sSL https://raw.githubusercontent.com/Limo123123/rpi5-bullseye/refs/heads/main/mesa | bash
```

# Updateing Mesa Driver with Pi-Kiss
Note: You can already use the Image in your Pi 5

1. Get Pi-Kiss
```curl -sSL https://git.io/JfAPE | bash ```

2.  Start Pi-Kiss (From The Start Menu or over shell. That doesn't matter)

3. Update Mesa
Go to Config->Update Vulkan
Run this Vulkan Updater to update Mesa Driver
Select the Mesa 24.x.x (That in the middle)
This will push Mesa to Version 24 which supports Pi 5

4. Put the SD-Card in your pi 5 and you are Ready to go!

# NOTE
The Desktop RPI OS Bullseye is **Clearly** not made for Pi 5.
Please dont Open any Issues in the Pi Forums when using this Dev Build!
the Image will still not work to 100% Correctly and I think it will never do