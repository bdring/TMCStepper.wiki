## SPI Daisy Chaining

### General Description

An alternate way to connect SPI devices is to [daisy chain](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface) the data lines. SPI devices are shift registers. As data is is received on the MOSI pin, data is shifted out on the MISO pin. You connect the MISO pin of one driver to the MOSI pin of the next driver. The last driver sends the MISO data back to the master. This uses less select lines because the they all share one select line.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/SPI_three_slaves_daisy_chained.svg/700px-SPI_three_slaves_daisy_chained.svg.png)

In the example shown above, to send data to second driver, you would send the data to the first driver, then send an equal number of bits to shift the data out of the first driver, into the second driver. All drivers will ignore the data until the select line is changed from low to high.

### Use With TMCStepper Library

The implementation used with this library can only change data on one driver at a time. It will send dummy data to other drivers as needed to get the data into and out of the targeted driver. This method is less efficient, with more data needed to be sent, but it uses less memory and has less impact on the original design of the library. These changes should not affect any existing sketches using this library.

Before sending data to the drivers, you need to set the number of drivers you are using with TMCxxxxStepper.set_axis_count(x). The max count is 6. Before using any functions, you must set the index of the drivers you want to target. The first driver is index 0.
```
TMC2130Stepper driver(CS_PIN, R_SENSE); // only create one driver object
driver.set_axis_count(2);

driver.set_axis(0);   // target the first driver
driver.begin();
driver.toff(5);                 // Enables driver in software
driver.rms_current(600);        // Set motor RMS current
driver.microsteps(16);          // Set microsteps to 1/16th

driver.set_axis(1);   // target the second driver
driver.begin();
driver.toff(5);                 // Enables driver in software
driver.rms_current(600);        // Set motor RMS current
driver.microsteps(16);          // Set microsteps to 1/16th
```



 
