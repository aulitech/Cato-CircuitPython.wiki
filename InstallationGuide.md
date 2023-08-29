## Programming Cato

Use our WebApp to upload your new settings, gestures, or bluetooth mappings to Cato. (IN DEVELOPMENT)

Before the Web App is finished, we will directly send you the files you need. Upload them to Cato following this procedure:

0. Plug Cato into your Computer with a working USB-C Cable

1. Put your Cato in "Bootloader Mode"
    - To do this, take a small pin (such as a paperclip or sim reset tool) and press the reset button on your Cato 2x
    - The board will reconnect under the base hardware name (Xiao-Sense)

2. Upload the bootloader (uf2). Often, it will have a descriptive name
    - This will take a moment (20 seconds)
    - This will also cause the board to reset and remount under a new USB name ("CIRCUITPY")

3. Upload all other files
    - Drag and drop the files from "Drag and Drop" release onto Cato
    - Be sure to move the Libraries folder as one whole block (do not unpack /lib)

4. Your Cato is programmed!
