# Beaglebone black LED example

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