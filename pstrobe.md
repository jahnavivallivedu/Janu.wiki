1.Generally pstrobe signal is used during write operation to select particular byte while writing the data from master to slave  
2.As APB protocol supports data transfer of 32 bit so pstrobe requires 4 bit to select 4 bytes of data.   
3.If write data bus to be valid completely without pstrobe signal  then entire 4 bytes(32 bits)of data should be transmitted so which consumes more power electrically, so by using pstrobe signal we can represent the entire 32 bit data with 4 bits by selecting the 4 bytes so that we can reduce the power and also we can reduce number of toggles    
   
  
![image](https://user-images.githubusercontent.com/113413253/206147067-b52d73e6-0810-4c43-aab8-fb24ae2a7b02.png)


 