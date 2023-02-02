# Wired AND connection in I2C  
<img width="765" alt="I2C AND" src="https://user-images.githubusercontent.com/113413253/215253384-f08d6d16-29e4-4ab2-925c-4dd0e7ea6f6b.png">    

<img width="343" alt="i2c " src="https://user-images.githubusercontent.com/113413253/215254152-4b796396-85c9-4568-9ccb-04d121de2daf.png">  


  In I2C there are 2 lines SCL and SDA  which are wired AND connection because as we know that in AND gate if any one of the input is 0 the output is 0 and if all the inputs are high then only the output is high, Similarly this happens in SCL and SDA lines. The wired AND connection of I2C comes in to picture when there is multi master arbitration. As I2C supports multi master communication so when multiple master wants use the same SDA and SCA lines ,if master 1 sends the data 0 on the SDA line and master 2 sends the data 1 on the same SDA line then master1 is selected because it sends  data 0  as SDA line is wire AND connection ,the input of master 1 is 0 so it is selected as the input of master 2 is 1 so master 2 is not selected. In this way both the SDA and SCA line are wire AND  connection

   


    
