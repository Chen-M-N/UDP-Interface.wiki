# How to receive data
This page shows how to receive data with Matlab, Python and Labview respectively.


***
##  Basic way of data communication
In this interface, the communication between Labview and other programming language is through bytes. Before sending the data to Labview, all data will be converted to single precision, which occupies **4 bytes**.

### 1. Receive data with Matlab: 

The receive process is a bit more complex than send process. In this code, the function "fread()" is used to received data from Labview.  
Here shows the steps to receive data:

> Step 1: use "fread()" function to receive byte.  
> Step 2: convert each byte into unsigned 8 bit integer, use function "unit8()".  
> Step 3: the function "typecast(data,'single')" will treat every four integers as every four bytes and converts them into single-precision number.  
> step 4: use "swapbytes()" to correct the order of bytes

Example:
```matlab
received_data=swapbytes(typecast(uint8(fread(obj.UDP)),'single'));
```
### 2. Receive data with Python:

The following shows the steps of receiving data in Python:  

> Step 1: use "socket.recev()" function to read bytes.  
> Step 2: use "struct.unpack('>f',bytes)" to convert every four bytes into a number.  

Example:  
``` Python
bytes=server.recv(4096)
for i in range(sim.UDP_data_packet_size):
     four_byte=byte[i*4:i*4+4]
     [y]=struct.unpack('>f',four_byte)
     self.received_data.append(y)
```
The above example shows how to scan bytes in UDP packets and convert them into numbers。

### 3. Receive data with Labview:
The process of sending data in Labview is similar to the process in Python.  

> Step 1: use "UDP Read Binary" function to receive bytes, the output is 8 unsigned bit integer and each integer represents a byte.  
> Step 2: in the for-loop, every four bytes will be combined into a single precision number through function "typecast".  
> Step 3: in the while loop, the numbers will be stored continuously, until all the bytes are scanned.  

Example:  
![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Labview%20UDP%20receive%20data.PNG)