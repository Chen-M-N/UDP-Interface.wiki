# Detailed System Design
This page includes the following content:
1. The way of data exchange 
2. The format of the command packet
3. The format of the data packet


***
## 1. The way of data exchange 
In this interface, the communication between Labview and other programming language is through bytes. Before sending the data to Labview, all data will be converted to single precision, which occupies four bytes.

### At Matlab side: 

The function "fwrite" can not only be used to send data to Labview but also can convert the data precision at the same time. 

Example: fwrite(obj.UDP,rand(4),'single');

### At Python side:
***
## 2. The format of the command packet