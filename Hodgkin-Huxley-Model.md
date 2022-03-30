# Hodgkin-Huxley Model
The Hodgkin-Huxley model is a mathematical model from 1952 that describes the action potential of a neuron. The model is computationally expensive but very accurate.

At a high level, the model attempts to describe the effect of an input current on a neuron. First, it describes how the current would be dissipated through release mechanisms in the neuron called ion channels. Any remaining current would result in an increase in the membrane potential (the charge of the neuron itself).

Because the release of charge through the ion channels is not instantaneous and the rate depends on the neurons current charge (membrane potential), the model consists of differential equations.

Let's take a look at the equation.

## The Equation
![image](https://user-images.githubusercontent.com/10747067/160758712-847df61b-4335-4aac-86f9-4ff7ee919075.png)
<!-- Latex: I = C_m\frac{dV_m}{dt} + g_K(V_m - V_K) + g_{Na}(V_m - V_{Na}) + g_l(V_m - V_l)) -->

Before we get into the details of the math, let's consider the different terms at a high level. The left side of the equation is the input to the neuron. The right side describes the dynamics of the neuron itself.

The first term on the right side of the equation describes the charge held by the neuron. The remaining terms describe the effects of the different ion channels (charge release valves). The major two are the potassium ion channel, sub-scripted by K, and the sodium ion channel, sub-scripted by Na. Because the potassium and sodium channels make up the majority of the ion channel effect on the neuron, the final term is a general catch all for the remaining ion channels and is sub-scripted with an l (a good example of the Pareto Principle).

Here are some slightly more detailed definitions of each of the terms:

|Symbol|Description|
|:----:|:---|
|![image](https://user-images.githubusercontent.com/10747067/160759401-c1f1d4e6-c9ba-4bd8-92c9-b720b54da93d.png)|The input current injected into the neuron.|
|![image](https://user-images.githubusercontent.com/10747067/160759479-d7f7b8a7-5270-4575-94ab-9553460b0a7d.png)|A constant. The capacitance of the neuron ("the amount of electric charge that must be added to an isolated conductor to raise its electric potential by one unit").|  
|![image](https://user-images.githubusercontent.com/10747067/160759613-dc439541-191b-4ccb-adfc-118435de2ccd.png)|The charge of the cell. Technically, the membrane potential which is the difference in electrical potential between the inside and outside of the neuron.|
|![image](https://user-images.githubusercontent.com/10747067/160759793-0cd4bff2-d385-48d2-8488-7d1af0fa9f0f.png)|A constant (55 mV). The membrane potential at which the potassium channel has no effect (it's reversal potential).|
|![image](https://user-images.githubusercontent.com/10747067/160760170-d2d93c84-0ec3-443b-8ed7-f81c4ca28d85.png)|The conductance of the potassium channels (how much charge they can conduct).|
|![image](https://user-images.githubusercontent.com/10747067/160759837-60611f81-3ff9-453c-b8c1-80e647c33bd1.png)|A constant (-77 mV). The membrane potential at which the sodium channel has no effect (it's reversal potential).|
|![image](https://user-images.githubusercontent.com/10747067/160760210-65920fbc-b825-45c7-98d3-0495126a8311.png)|The conductance of the sodium channels (how much charge they can conduct).|
|![image](https://user-images.githubusercontent.com/10747067/160759903-f890a346-8ee5-4cf2-9195-167a96dde31d.png)|A constant (-65 mV). The membrane potential for which there is no general charge leakage.|
|![image](https://user-images.githubusercontent.com/10747067/160760050-f4fea714-c0ca-4c06-a4dc-bd80883a942c.png)|The conductance for general charge leakage (how much charge is leaked).|


## Sources
https://neuronaldynamics.epfl.ch/online/Ch2.S2.html

https://en.wikipedia.org/wiki/Hodgkin%E2%80%93Huxley_model

Han, Chan Sik, and Keon Myung Lee. "A Survey on Spiking Neural Networks." International Journal of Fuzzy Logic and Intelligent Systems 21.4 (2021): 317-337.
