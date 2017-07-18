Target : TMS320C6713
Emulator : XDS510 USB

1. Project -> Import Legacy CCSv3.3 Project

2. Select a project file, then choose Copy projects into workspace(in my case)

3. click next

4. Select 'Automatically determine ..." and click finish

5. If "could not open source file 'cls.h'" error occured, you should follow some steps below
    1) If you didn't install C6000 library, download it from TI homepage and install it - 
http://www.ti.com/tool/sprc090
    2) Open the project's properties.
    3) Go to 'Build -> C6000 Compiler -> Include Options' tab
    4) Add(or Change) #include search path(C6000 lib. installed path. In my case, "C:\ti\C6xCSL\include")
    5) Go to 'Build -> C6000 Linker -> File Search Path' tab
    6) Add(or Change) library search path at the bottom list(C6000 lib installed path. In my case, "C:\ti\C6xCSL\include")

6. If "could not open source file 'fastmath67x.h'" error occured, you should follow some steps below
    1) If you didn't install DSP Math library, download it from TI homepage and install it -
 http://www.ti.com/tool/mathlib
    2) Open the project's properties.
    3) Go to 'Build -> C6000 Compiler -> Include Options' tab
    4) Add(or Change) #include search path(DSP Math lib. installed path. In my case, "C:\ti\c67xmathlib_2_01_00_00\inc")
    5) Go to 'Build -> C6000 Linker -> File Search Path' tab
    6) Add(or Change) library search path at the bottom list(DSP Math lib. installed path. In my case, "C:\ti\c67xmathlib_2_01_00_00\lib")

7. If some error occured in each file, change each file properties(in my case, I found two errors in 'Object file directory' and 'Assembly file directory' in 'Build -> C6000 Compiler -> Advanced Options -> Directory Spectifier' menu)

8. Click 'View -> Target Configurations' in menu bar

9. Right click 'User Defined -> New Target Configuration' in 'Target Configurations' window

10. Type File name and click finish

11. Double click '*.ccxml'

12. Select the emulator and target DSP. Then click 'Test Connection'

13. Right click on *.ccxml and select 'Launch Selected Configuration' in 'Target Configurations' window 

14. Power on Device, check out connection device with emulator

15. On CCS Debug mode, click 'Run -> Connect Target' in menu bar, or 'Alt + Ctrl + C'

* below error occured, check out board soldering status. In my case, there is a bad soldering point at oscillator. so there is no pulse on the board but power source

Error connecting to the target:
Error 0x80000200/-1063
Fatal Error during: OCS, 
Bad Target Silicon Revision Number
Please check your multi-processor configuration.
The number of devices in the JTAG scan path
must be correct for the silicon revision to be read.