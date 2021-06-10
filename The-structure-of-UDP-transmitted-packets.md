# The structure of UDP transmitted packets
This page will introduce the following content:  
1. The basic data flow of this system  
2. The structure of data packets  
3. The structure of command packets  

**Note that** although UDP already has its own header, it's still necessary to design a new header to meet the needs of specific scenarios.
##  1. The basic data flow of this system (current version) 


![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/basic%20data%20flow.PNG)

##  2. The structure of data packets  
### Design considerations:
> * Header ID=2: The Header ID is added so that Labview can identify whether it is a data packet or a command packet.  
> * Total number of data packets: Sometimes too much data needs to be transferred, so multiple data packets are needed to transmit data. And Labview needs to know when the data transfer is complete.
> * Data payload size: To tell Labview the size of valid data.
> * Data type: Sometimes the input data may be random bits, sometimes the input data may be IQ sample.
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/The%20structure%20of%20data%20packets.PNG" width="900" height="125"> 
</div>

##  3. The structure of command packets  
### Design considerations:
> * Header ID=2: The Header ID is added so that Labview can identify whether it is a data packet or a command packet.  
> * Total number of data packets: Sometimes too much data needs to be transferred, so multiple data packets are needed to transmit data. And Labview needs to know when the data transfer is complete.
> * Data payload size: To tell Labview the size of valid data.
> * Data type: Sometimes the input data may be random bits, sometimes the input data may be IQ sample.
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/The%20structure%20of%20data%20packets.PNG" width="900" height="125"> 
</div>

##  2. The structure of data packets  
### Design considerations:
> * Header ID=2: The Header ID is added so that Labview can identify whether it is a data packet or a command packet.  
> * Total number of data packets: Sometimes too much data needs to be transferred, so multiple data packets are needed to transmit data. And Labview needs to know when the data transfer is complete.
> * Data payload size: To tell Labview the size of valid data.
> * Data type: Sometimes the input data may be random bits, sometimes the input data may be IQ sample.
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/The%20structure%20of%20data%20packets.PNG" width="900" height="125"> 
</div>
