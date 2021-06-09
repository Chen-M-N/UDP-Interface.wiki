# How to receive data
This page shows how to receive data with Matlab, Python and Labview respectively.


***
##  Basic way of data communication
In this interface, the communication between Labview and other programming language is through bytes. Before sending the data to Labview, all data will be converted to single precision, which occupies **4 bytes**.

### 1. Receive data with Matlab: 

The receive process is a bit more complex than send process. In this code, the function "fread()" is used to received data from Labview.  
Here shows the steps to receive data:

Step 1: use "fread()" function to receive byte.  
Step 2: convert each byte into unsigned 8 bit integer, use function "unit8()".  
Step 3: the function "typecast(data,'single')" will treat every four integers as every four bytes and converts them into single-precision number.  
step 4: use "swapbytes()" to correct the order of bytes

Example:
```matlab
received_data=swapbytes(typecast(uint8(fread(obj.UDP)),'single'));
```
### 2. Receive data with Python:
The process of sending data in python will be a bit more complicated. Here shows the steps to send data in Python.  

Step 1: use "np.single" function to convert data type into single precision.  
Step 2: use "bytearray" function to get the byte form  of data.  
Step 3: reverse the byte order to get correct order.  
Step 4: use "socket.sendto" to send data to Labview.  

Example:  
``` Python
databyte=bytearray(np.single(data))
databyte.reverse()
socket.sendto(databyte,LabviewAddress)
```
### 3. Receive data with Labview:
The process of sending data in Labview is similar to the process in Matlab.
Step 1: reinterpret data to single precision
Step 2: use type cast to get bytes
Step 3: use function "UDP Write Binary" to send data

Example:  
![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Labview%20send%20data.PNG)