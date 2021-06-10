# How to send data
This page shows how to send data with Matlab, Python and Labview respectively.


***
##  Basic way of data communication
In this interface, the communication between Labview and other programming language is through bytes. Before sending the data to Labview, all data will be converted to single precision, which occupies **4 bytes**.

### 1. Send data with Matlab: 

The function "fwrite" can not only be used to send data to Labview but also can convert the data precision at the same time.   

Example:
```matlab
fwrite(obj.UDP,rand(data),'single');
```
### 2. Send data with Python:
The process of sending data in python will be a bit more complicated. Here shows the steps to send data in Python.  

> Step 1: use "np.single" function to convert data type into single precision.  
> Step 2: use "bytearray" function to get the byte form  of data.  
> Step 3: reverse the byte order to get correct order.  
> Step 4: use "socket.sendto" to send data to Labview.  

Example:  
``` Python
databyte=bytearray(np.single(data))
databyte.reverse()
socket.sendto(databyte,LabviewAddress)
```
### 3. Send data with Labview:  
> The process of sending data in Labview is similar to the process in Matlab.  
> Step 1: reinterpret data to single precision.  
> Step 2: use type cast to get bytes.  
> Step 3: use function "UDP Write Binary" to send data.  

Example:  
![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Labview%20send%20data.PNG)