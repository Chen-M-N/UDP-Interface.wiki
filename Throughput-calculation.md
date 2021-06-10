# Throughput calculation

This page will introduce how to calculate the throughput of this interface.

In each clock cycle, if the terminal "ready for output" is high, the read FIFO module will send four bytes to the write FIFO module. Therefore, the theoretical maximum throughput is 4bytes x80Mhz=320MB/s. But in real scenes, this output is not always high level.  
Hence the previous formula can be modified into the following form：
<p align=center> 
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{\Delta&space;valid&space;\,&space;iteraions}{\Delta&space;total&space;\,iterations}\times&space;4bytes&space;\times&space;80Mhz" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{\Delta&space;valid&space;\,&space;iteraions}{\Delta&space;total&space;\,iterations}\times&space;4bytes&space;\times&space;80Mhz" title="\frac{\Delta valid \, iteraions}{\Delta total \,iterations}\times 4bytes \times 80Mhz" /></a>
<\p>  

***
The following is the steps to calculate throughput in Labview.  
**First**: The function in FPGA will always count valid iterations and total iterations:

![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/FPGA%20Throughput%20calculation.PNG)

**Secondly**: The function in Labview will calculate the throughput.

![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Throughput%20calculation%20Labview%20Host.PNG)

**Thirdly**: This function is used to show the Throughput versus Time diagram.  

<div align=center>
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/System%20overview.png" width="900" height="305"> 
</div>
