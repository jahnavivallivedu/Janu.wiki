# I2C Arbitration  

In I2C we have multi-master and multi-slave concept which uses only two lines to communicate with each other.  

<img src="https://user-images.githubusercontent.com/110411714/216257062-084158a8-167c-4554-9dfd-5ba4bdb314a0.png" width="400" height="300">

                    Fig-1: I2C Multi-master and Multi-slave connection.  

* Several I2C multi-masters can be connected to the same I2C bus and operate concurrently. So, if both trying to transmit different data onto **SDA** line then data will be lost.  

* I2C uses a method of clock synchronization and arbitration to ensure that one controller that gains control and does so without compromising its communication. This Bus arbitration occurs only when two or more masters start a transfer at the same time. 

* However, it may happen that two masters start a transfer at the same time. During the transfer, the masters constantly monitor SDA and SCL. If one of them detects that SDA is low when it should actually be high, it assumes that another master is active and immediately stops its transfer. This process is called arbitration.  

## we will see how are the controllers use arbitration to determine which controller wins the bus without disruptive contention.  

![i2c arbitration](https://user-images.githubusercontent.com/110411714/216257919-201e66fb-0bb5-4df5-a73a-d947e5013a85.jpeg)

                    Fig-2: Arbitration Explination using waveform.  

* After synchronizing the clocks, arbitration is done on **SDA** line, both controllers transmit data normally on **SDA** line, sending their communication to the intended target device.  

* Similar to SCL, SDA is also a **wired-AND connection**.  

* Both controllers also monitor **SDA** for the resulting communication. The first controller which transmit a low bit wins arbitration where as the other controller transmit a high bit  so it loses arbitration.  

* From above Fig-2 Master 1 is sending **' 0 '** bit and Master 2 is sending **' 1 '** bit at 4th clock pulse. So, both the SCL and SDA lines are Wired-AND connection. So, the Master which sends bit **' 0 '** will get the SDA line and the other will be waiting until **stop** condition.  

* The controller that wins arbitration does not have its communication disrupted. The controller device that loses arbitration stops its transmission, and the controller device that wins arbitration continues its communication uninterrupted.  