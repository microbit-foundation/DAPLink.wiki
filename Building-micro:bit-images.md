
* Build kl26z bootloader
* Build kl26z_microbit_if 
* Activate Python virtual environment. In PowerShell:
    ```
    .\venv\Scripts\activate.ps1
    ```
    Or Command Prompt:
    ```
    venv\Scripts\activate.bat
    ```
* Go into the tools directory
    ```
    cd tools
    ```
* Create the ROM config settings (address from https://github.com/ARMmbed/DAPLink/blob/master/source/hic_hal/freescale/kl26z/daplink_addr.h#L45)
    ```
    python generate_config.py --addr 0x1FC00 --auto_rst 1 --automation_allowed 0 --overflow_detect 0
    ```
* Combine all the hex images
    ```
    python combine_images.py --hex kl26z_bl.hex --hex kl26z_microbit_if.hex --hex settings.hex --output_file firmware_image.hex
    ```
* Once you are done, exit the virtualenv
    ```
    deactivate
    ```

