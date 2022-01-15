# Build Environment

Install [Microchip/Atmel Studios 7](https://www.microchip.com/content/dam/mchp/documents/parked-documents/as-installer-7.0.2542-web.exe).

Navigate to View -> Properties Window -> Device.
   Verify current device is "ATmega328P".

Navigate to View -> Properties Window -> Tool.
   Verify the selected debugger/programmer is "MPLAB PICkit 4" with "ISP" interface.

Connect [MPLAB PICkit 4](https://www.microchip.com/en-us/development-tool/PG164140) to device.

Select Build -> Build Solution to build the source.

Select Debug -> Start Without Debugging to flash onto device.

