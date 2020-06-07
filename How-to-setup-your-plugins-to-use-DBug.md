
# Step 1
- Add CSModule base class to your project or add the methods to your existing one

[CSModule.hpp](https://github.com/captainssounds/vcv-CaptainsSounds/blob/master/src/CSModule.hpp)

[CSModule.cpp](https://github.com/captainssounds/vcv-CaptainsSounds/blob/master/src/CSModule.cpp)

# Step 2
- Use CSModule as a base class for your module (skip this step if you have added lines to your own)

[Example Module](https://github.com/captainssounds/vcv-CaptainsSounds/blob/master/src/Dip.hpp)

# Step 3
- Add the following type definition to a constants file or one of your base classes

`typedef char DBugMessages[20][256];`

# Step 4
- Setup and send data to DBug from within your module - Max 20 lines, 256 char

 ` if (dBugConnected()) {

        DBugMessages debugMsg;

        sprintf(debugMsg[0], "LP Param: %f", lpParam);

        sprintf(debugMsg[1], "LP Freq: %f", lpFrequency);

        sprintf(debugMsg[2], "HP Param: %f", hpParam);

        sprintf(debugMsg[3], "HP Freq: %f", hpFrequency);

        sprintf(debugMsg[4], "Input Voltage: %f", inputV);

        sprintf(debugMsg[5], "Output Voltage: %f", outputV);

        sendToDBug(debugMsg);

    }`

# That's it!
Please reach out if you have any issues. 