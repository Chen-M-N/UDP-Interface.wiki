# System and packet structure
This page will introduce the following content:  
1. The basic structure of this system  
2. The structure of data packets  
3. The structure of command packets  

**Note that** although UDP already has its own header, it's still necessary to design a new header to meet the needs of specific scenarios.
##  1. The basic structure of this system (current version)  
The following steps will show the data flow to make the design ideas easier to understand:  
> Step 1. The data and command sent to Labview Host Receiver, the header ID and header content will be removed after the header information is read.   
> Step 2. The TX, RX command and simulation parameters will be sent to FPGA Registers to control TX and RX.  
> Step 3. Write data to FIFO (From Host to Target).  
> Step 4. Read data from FIFO (From Target to Host).  
> Step 5. Send data to Matlab. (Here, assuming that Matlab already knows all the simulation parameters. (e.g.Total number of data packets...))


![](https://github.com/Chen-M-N/UDP-Interface/blob/814cf8db3ec882e0bc32c85605569fdbf2725d35/The%20basic%20data%20flow.PNG)

##  2. The structure of data packets  
### Design considerations:
> * Header ID=2: The Header ID is added so that Labview can identify whether it is a data packet or a command packet.  
> * Total number of data packets: Sometimes too much data needs to be transferred, so multiple data packets are needed to transmit data. And Labview needs to know when the data transfer is complete.
> * Data payload size: To tell Labview the size of valid data.
> * Data type: Sometimes the input data may be random bits, sometimes the input data may be IQ sample.
<div align=center>
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/The%20structure%20of%20data%20packets.PNG" width="900" height="125"> 
</div>

##  3. The structure of command packets  
### Design considerations:
> * The design considerations are similar to the structure of data packets.
<div align=center>
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/The%20structure%20of%20command%20packets.PNG" width="900" height="225"> 
</div>


