## CLOCK STRETCHING  

In I2C, clock stretching is a feature that allows a slave device to slow down or extend the clock cycle by holding the SCL (clock) line low. This is done when the slave needs more time to process the data or complete a task.  


The typical I2C waveform during normal communication looks like this:


![without clock stretch](https://user-images.githubusercontent.com/113415458/215681506-8142f330-988d-454f-95c5-870c4f00216c.png)



1. The master generates a start condition, which is a high-to-low transition on the SDA (data) line while SCL is high.  
2. The master sends the slave address and a read/write bit to initiate communication.  
3. The slave acknowledges the address by pulling the SDA line low.  
4. The master and slave exchange data bytes, with the master generating the clock pulses and the slave driving the data line.  

When a slave device needs to stretch the clock cycle, it holds the SCL line low. The typical waveform during clock stretching looks like this:


![with clock stretch](https://user-images.githubusercontent.com/113415458/215681553-7ec4730a-dbf1-4466-831e-03d2077f12e3.png)



1. The master generates a start condition and sends the slave address and read/write bit.  
2. The slave acknowledges the address and pulls the SDA line low.  
3. The slave holds the SCL line low to stretch the clock cycle.   
4. The master continues to generate clock pulses, but it must wait for the slave to release the clock line before it can continue communication.

Once the slave has completed its task, it releases the SCL line, allowing the clock cycle to continue. The master and slave can then exchange data bytes as usual.  
