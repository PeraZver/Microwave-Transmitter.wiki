Firmware is based on Arduino/C++ code that can be found in SW folder.
 
There are multiple code examples in that folder, but the one you need is 'Basic' example. This example contains basic, user configurable, functionality of the transmitter. In it, the user can choose multiple options: adjust PLL paramters of MAX2871, filter, attenuation, etc. User can also read out settings of MAX2871 chip as well as RSSI detector output.

The firmware is made for Teensy 3.2 but is also compatible with Teensy 3.1 and LC. 

***
### Initialization
The code begins with initialization of SPI port and pin mode settings of the Teensy. It makes sure that that all output and input pins are set properly and all chip-enable signals active. Then, it initializes MAX2871 chip. Initialization of MAX2871 is achieved by writing registers 5 to 0, twice. Registers of MAX2871 are 32 bits long, so we need 4 times 8-bit SPI transmission for one register transmission. Function `MAX2871_SPI_tx(uint32_t data)` handles this transmission. 

Switches SKY and attenutator PE4311 do not need special initialization procedure. Switches are initialized for filter 4 (broadest bandwidth) and attenuation for 0 dB. 

### User interface

When the initialization is completed, program enters the loop mode where it waits for user input from serial terminal. Depending on received character, various functions are executed. For instance, functions where only one character is required, like `e`, `d` or `g` will do simple tasks: enable/disable RF output and read out register content of MAX2871. Other function require more characters to proceed. For instance, `rv`, `rt`, `px`, or `fx`, where different ADC settings or power outputs are selected. And finally, there are functions that require numbers to be entered, such as `Nxa`, `Fxa`, `Mxa`, `Rxa`, and `Dx`. These functions are setting PLL parameters of MAX2871 and output divider. Since the number x can have between 1 to 5 digits, it is necessary to create serial buffer that will store the number from serial input and convert it to integer. This is done in function `String2Int()`. To avoid large buffers and memory space waste, it is necessary to terminate input with character 'a'. This is how function `String2Int()` knows user entered desired value. Keep in mind that this doesn't apply to function `Dx`. This is because divider can only have 1-digit input (from 0 to 7) and serial buffer is not needed there. 
