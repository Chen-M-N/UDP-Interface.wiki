This page will introduce how to set test parameters.

## Set Parameters in Matlab
> Step 1. Find UDP_Interface.m file, you can find the place to set the parameters at the top of this file.  
> Step 2. Set Data generation part, comment out the data you don’t want to transmit.  
> Step 3. Run UDP_Interface.m file.  
**Note: UDP_data packet size must be smaller than 60!**
``` Matlab
%% Data generation
% sim_parameters.matrix = rand(sim_parameters.K,sim_parameters.M)+1i*rand(sim_parameters.K,sim_parameters.M);
sim_parameters.random_bit=randi(2,1,sim_parameters.data_size)-1;
```
## Set Parameters in Python 

> Step 1. Find sim_parameters_class.py file, you can set parameters in this file.  
> Setp 2. Find UDP Interface.py file, in the data generation part, comment out the data you don’t want to transmit.  
> Step 3. Run Interface.py file.  
**Note: Support any UDP_data packet size**
``` Python
#   sim.data=np.random.randint(5,size=sim.data_size) #generate random int with data_size 
    sim.array=np.random.rand(sim.K,sim.M)+1j*np.random.rand(sim.K,sim.M) #generate random complex array
#   sim.array=np.random.rand(sim.K,sim.M)       #generate random real array
```