Instructions to build full images (bootloader + interface + settings) for the micro:bit kl26z interface chip:

* Create a folder called `hex` in the project root directory
* Build kl26z bootloader project
    * Copy the kl26z_bl.hex to the `hex` folder
* Build kl26z microbit interface project
    * Copy the kl26z_microbit_if.hex to the `hex` folder
* Activate Python virtual environment. In PowerShell:
    ```
    .\venv\Scripts\activate.ps1
    ```
    Or Command Prompt:
    ```
    venv\Scripts\activate.bat
    ```
* Create the ROM config settings (address from https://github.com/ARMmbed/DAPLink/blob/master/source/hic_hal/freescale/kl26z/daplink_addr.h#L45)
    ```
    python tools/generate_config.py --addr 0x1FC00 --auto_rst 1 --automation_allowed 0 --overflow_detect 0 --output_file hex/settings.hex
    ```
* Combine all the hex images
    ```
    python tools/combine_images.py --hex hex/kl26z_bl.hex --hex hex/kl26z_microbit_if.hex --hex hex/settings.hex --output_file hex/full_firmware_image.hex
    ```
* Once you are done, exit the virtualenv
    ```
    deactivate
    ```


### Notes on building 0241 image

* Need to add this patch: Unique ID: 9900000040294e45003d60180000002d0000000097969901
* generate_config.py script does not have the `overflow_detect` flag

