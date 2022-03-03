### **I. Microchip Studios**
__________
#### **Setup:**
   1. Install [Microchip/Atmel Studios 7](https://www.microchip.com/content/dam/mchp/documents/parked-documents/as-installer-7.0.2542-web.exe).

   2. Navigate to Project -> Properties... -> Device. 
      - Verify current device is "ATmega328P".

   3. Navigate to Project -> Properties... -> Tool. 
      - Verify the selected debugger/programmer is "MPLAB PICkit 4" with "ISP" interface.

   4. Connect [MPLAB PICkit 4](https://www.microchip.com/en-us/development-tool/PG164140) to device.
__________
#### **Build source code:**
   - Select Build -> Build Solution.
__________
#### **Flash onto device:**
   - Select Debug -> Start Without Debugging.
__________
#### **Add New Components:**
   1. Select Project -> Add Existing Item.
   2. Select File to Add.
   3. Select Add As Link.
   4. Navigate to Project -> Properties... -> Toolchain.
   5. Under AVR/GNU C Compiler, select Directories.
   6. Add directories to header files.

__________
### **II. cmake**
TBD

