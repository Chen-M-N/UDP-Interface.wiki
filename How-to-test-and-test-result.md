This page will introduce how to test the interface and test results.

## This page include the following content  
> 1. Test flow chart
> 2. Matlab test code and it's result
> 3. Python test code and it's result

***
### 1. Test flow chart

<div align=center>
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Test%20process%201.PNG" width="300" height="900"> 
<\div>  

<div align=left>
<\div>


## 2. Matlab test code and it's result
The following shows the corresponding Matlab test code:
``` Matlab
obj = UDP_func(UDP);
obj = do_open_UDP(obj);
obj = set_TX_parameters(obj,TX_Frequency,TX_Sample_Rate,sim_parameters);
obj = set_RX_parameters(obj,RX_Frequency,RX_Sample_Rate,sim_parameters);
Nevents=200;
for j=1:Nevents
disp(['Test process : ',num2str((j/Nevents)*100),'%']);
disp(['This is the ', num2str(j), 'th iteration']);   
sim_parameters.random_bit=randi(2,1,sim_parameters.data_size)-1;
obj = do_UDP_write_data(obj,sim_parameters);
obj = do_UDP_read(obj);
obj = do_evaluate(obj,sim_parameters);
if(obj.retransmission==1)
    break
end
disp('-------------------------------------------');
disp(' ');
disp(' ');
disp('' );
end
obj = do_UDP_close(obj);
``` 
The screenshot below shows the test results, Matlab will receive two kinds of information packets, the first is a data packet, and the second is a status packet, when the data packet is received, Matlab will print "New data packet received", when the status packet is received, Matlab will print "Waiting for new packets" and "The average throughput is...".  
**If the data packet is still not received after receiving four status packets in a row, the data packet transmission is considered to be over.** After that, Matlab starts to print the final status and checks the data and prints relevant information. 
<div align=center>
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Matlab%20Result.png" width="500" height="700"> 
<\div>  

<div align=left>
<\div>

## 3. Python test code and it's result

Python's test process is similar to Matlab.
<div align=center>
<img src="https://github.com/Chen-M-N/UDP-Interface/blob/wiki/Python%20test%20result.png" width="1200" height="700"> 
<\div>  
