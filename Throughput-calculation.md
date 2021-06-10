# Throughput calculation

This page will introduce how to calculate the throughput of this interface.

**First**, in each clock cycle, if the terminal "ready for output" is high, the read FIFO module will send four bytes to the write FIFO module. Therefore, the theoretical maximum throughput is 4bytes x80Mhz=320MB/s. But in real scenes, this output is not always high level.  
Hence the previous formula can be modified into the following form：
<div align=center> 
<a href="https://www.codecogs.com/eqnedit.php?latex=\frac{valid&space;\,&space;iteraions}{total&space;\,iterations}\times&space;4bytes&space;\times&space;80Mhz" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{valid&space;\,&space;iteraions}{total&space;\,iterations}\times&space;4bytes&space;\times&space;80Mhz" title="\frac{valid \, iteraions}{total \,iterations}\times 4bytes \times 80Mhz" /></a>
<\div>

![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/FPGA%20Throughput%20calculation.PNG)

![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Throughput%20calculation%20Labview%20Host.PNG)

![](https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Throughdiagramm.PNG)