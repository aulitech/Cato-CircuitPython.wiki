## Programming Cato

Use our WebApp to upload your new settings, gestures, or bluetooth mappings to Cato. (IN DEVELOPMENT)

Before the Web App is finished, I will directly send the files you need to you, and you will upload them to Cato following this procedure:

0. Plug Cato into your Computer with a working USB-C Cable
    - To ensure that Cato is writable, please restart Cato (press button with SIM tool) while Cato is plugged in.
    - No longer mandatory, can skip the reset on usb-connect

1. Put your Cato in "Bootloader Mode"
    - To do this, take a small pin (such as a paperclip or sim reset tool) and press the reset button on your Cato 2x
    - The board will reconnect under the base hardware name (Xiao-Sense)

2. Upload the file titled "firmware.uf2"
    - This will take a moment (20 seconds)
    - This will also cause the board to reset and remount under the name of the UF2 ("CIRCUITPY")

3. Upload all other files
    - Be sure to move the Libraries folder as one whole block - it needs to be in a folder of that exact name for device operation

4. Your Cato is programmed!
    - If it misbehaves, simply restart it once by pressing the reset button with your SIM tool / Paperclip.
