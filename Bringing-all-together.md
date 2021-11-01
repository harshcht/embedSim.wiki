Now let's bring all the components we have created in one simulation and check the results 
The rlc filter (used to model a buck converter as well as an inverter) will have two nodes, one for input and output. The mdoel will read the value in the input node and whatever is the output value will be assigned to the output node (internally this value is stored in the address pointed by the output node pointer). 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2014-08-36.png)

The diagram above clearly shows how this works. Node 2 is the pwm duty cycle source, this will have a value between zero and one defining the duty cycle with which the pwm_source operates. The output of the pwm_source (node 0) acts as the input of the power converter which then converter. The converters operates as is described in previous sections and gives an output to node 1. 

The following code can be used to run the simulation : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2014-22-47.png)

The result of this simulation is : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2014-09-58.png)


Magnifying the output we can see the pwm signals and output voltage more clearly : 

![](https://github.com/harshcht/embedSim/blob/main/wiki_images/Screenshot%20from%202021-11-01%2014-10-36.png)