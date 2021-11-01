As a first example, lets take the buck converter. 

# Modelling the converter : 
The schematic of a buck converter would look something like : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/buck_converter.png)

S1 and S2 will be turned in in a complementary manner

The output would be given by : 

                                          Vo = dVin

where 0<d<1 is the duty cycle (fraction of time for which S1 is on) of the buck converter.

## Modelling the converter for simulation : 
In the on state when S1 is on and S2 is off the circuit is : 

 ![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2013-49-38.png)

In the d' cycle when S1 is on and S2 is off the circuit is given by : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2013-50-05.png)


Assuming that both the switches have an on resistance of r, the converter can be modelled by : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2013-51-05.png)

here the vin will be a square pulse with a duty cycle (on time fractin) d and on voltage Vin (the power supply voltage). 

## Mathematical formulation 
Mathematically the buck converter can be modelled using a rLC filter (with a square wave input) the equations given by : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2013-52-31.png)
![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2013-53-28.png)


A basic forward euler formulation of these is created and implemented in python for the purpose of modelling the converter