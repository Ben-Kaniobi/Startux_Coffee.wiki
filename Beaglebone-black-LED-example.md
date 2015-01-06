# Beaglebone black LED example

## BFH-Cape pins

    LED_1 :  61          BTN_1 :  49
    LED_2 :  44          BTN_2 : 112
    LED_3 :  68          BTN_3 :  51
    LED_4 :  67          BTN_4 :   7


## Example

```cpp
#include <iostream>
#include <fstream>
using namespace std;
```
```cpp
ofstream fd;

fd.open("/sys/class/gpio/export");
if(fd.is_open())
{
	fd << "61";
	fd.close();
}

fd.open("/sys/class/gpio/gpio61/direction");
if(fd.is_open())
{
	fd << "out";
	fd.close();
}

fd.open("/sys/class/gpio/gpio61/value");
if(fd.is_open())
{
	fd << "1";
	fd.close();
}

fd.open("/sys/class/gpio/unexport");
if(fd.is_open())
{
	fd << "61";
	fd.close();
}
```