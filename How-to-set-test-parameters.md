This page will introduce how to set test parameters.

## Set Parameters in Matlab
> 1. Find UDP_Interface.m file, you can find the place to set the parameters at the top of this file.
> 2. Set Data generation part, comment out the data you don’t want to transmit.
``` Matlab
%% Data generation
% sim_parameters.matrix = rand(sim_parameters.K,sim_parameters.M)+1i*rand(sim_parameters.K,sim_parameters.M);
sim_parameters.random_bit=randi(2,1,sim_parameters.data_size)-1;
```
## Set Parameters in Python 