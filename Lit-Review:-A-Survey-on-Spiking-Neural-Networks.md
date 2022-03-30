# Lit Review: A Survey on Spiking Neural Networks

Reviewed by W. Max Lees on March 29th, 2022

Published: 2021

https://www.dbpia.co.kr/Journal/articleDetail?nodeId=NODE10818736

> Han, Chan Sik, and Keon Myung Lee. "A Survey on Spiking Neural Networks." International Journal of Fuzzy Logic and Intelligent Systems 21.4 (2021): 317-337.

## Overview

_A Survey on Spiking Neural Networks_ provides a broad, shallow overview of the state-of-the-art for Spiking Neural Networks (SNNs) as of 2021. 

Sections of note:
* Overview of the biological neuron
* Approximations of the biological neuron in mathematical terms
* Learning algorithms in SNNs (the majority of the paper)
* A glimpse at hardware implementations of SNNs

## Sections Of Note
### Biological Neurons
The brain has over 86 billion neurons.

Neurons pass information via spike trains. These are electrical impulses which travel through a neuron resulting in the release of neurotransmitters from one neuron to another.

Neurons consist of
* Soma or cell body
* Dendrites (receivers)
* Axons (transmitters)

Dendrites and axons are connected via synapses, where neurotransmitters are released. Axons releasing neurotransmitters can either cause an increase or decrease in the downstream neuron's action potential.

### Mathematical Neuron
This section of the paper discusses multiple mathematical models of the biological neuron. The section seemed to be missing a lot of critical information for someone totally new to the area to understand so I have supplemented the information in the survey with information from other sources.

#### Hodgkin-Huxley model
Original mathematical model of a neuron. Computationally expensive but very accurate.

![image](https://user-images.githubusercontent.com/10747067/160701217-fa000527-d38d-4c41-bb7d-7cd7a1fbf027.png)
[source](https://en.wikipedia.org/wiki/Hodgkin%E2%80%93Huxley_model)

Where

_I_ is the total charge of the neuron.  
_Cm_ is the capacitance of the neuron ("the amount of electric charge that must be added to an isolated conductor to raise its electric potential by one unit").  
_Vm_ is the membrane potential which is the difference in electrical potential between the inside and outside of the neuron.  
_Vk_ is the membrane potential at which the potassium channel has no effect (it's reversal potential).  
_Gk_ is the conductance of the potassium channels (how much charge they can conduct).  
_Vna_ is the membrane potential at which the sodium channel has no effect (it's reversal potential).  
_Gna_ is the conductance of the sodium channels (how much charge they can conduct).  
_Vl_ is the membrane potential for general charge leaking not through specific channels.  
_Gl_ is the conductance for general charge leaking not through specific channels.

##### An interpretation

The first term:  
The previous charge that the neuron had.

The second term:  
The amount of positive charge being brought in or pushed out through potassium ion channels where the difference in V determine whether charge is coming in or going out.

The third term:  
The amount of positive charge being brought in or pushed out through sodium ion channels.

The fourth term:  
The amount of positive charge being brought in or pushed out by non-ion channel means.

#### Leaky Integrate-and-Fire (LIF)
The Leaky Integrate-and-Fire model is much more commonly used. Makes some simplifications over the Hodgkin-Huxley model. Specifically, rather than modeling the ion channels in a biological neuron, it approximates their effect by incorporating them into a resistance term and a rest voltage.

![image](https://user-images.githubusercontent.com/10747067/160724256-81bca73f-8372-4f7e-a772-1d14b0a37c00.png)

There are two new variables we haven't seen here.

_R_ represents the resistance of the cell membrane.
_Vrest_ controls the target resting voltage of the cell in the absence of external input.

#### Integrate-and-Fire (IF)
The Integrate-and-Fire model simplifies further by removing the leaking electric charge.

![image](https://user-images.githubusercontent.com/10747067/160724009-bff59966-236e-4082-b7fe-c91b22ccecde.png)

#### Spike Response Model (SRM)
The SRM introduces kernel functions rather than relying on differential equations to calculate the current action potential of the neuron.

![image](https://user-images.githubusercontent.com/10747067/160726014-59d0b2d1-5aea-49ce-ae97-f6e7ab960c29.png)
[source](https://en.wikipedia.org/wiki/Spike_response_model)

_t f_ is the spike time of spike f 
_n_ is a function that describes the neurons voltage during and after a spike given the time since the spike occurred. Because this trends towards zero, instead of using tf for all f, we can simplify by only looking at the most recent spike (which is what the survey paper does).
_k_ is a function that describes the effect that an input spike would have from time s on time t.
_I(t-s)_ is the input from time t-s on the neuron.

##### An interpretation
The first term:  
Describes the state that the neuron would be in after it passed the firing threshold.

The second term:  
Integrates all of the input signals the neuron has ever received and their effect on the neuron.

The third term:  
The neuron's resting voltage. We can make this zero to simplify the equation which is what the survey did.

#### The Izhikevich Model
Source: https://www.izhikevich.org/publications/spikes.pdf

This section is intentionally a stub. I will provide more information after reading the source paper.

This model is as simple to calculate as the Integrate-And-Fire model but as accurate as the Hodgkin-Huxley Model. It was created by fitting a system of differential equations to real neuron spike trains.

![image](https://user-images.githubusercontent.com/10747067/160727141-e1ddcac3-78cd-4dfd-bc86-718b9b3bee25.png)
[source](https://medium.com/geekculture/the-izhikevich-neuron-model-fb5d953b41e5)

_a_ is a hyperparameter that can tune how quickly the neuron refactors after spiking.
_b_ is a hyperparameter that can tune how sensitive the neuron is to its inputs.


**TO BE CONTINUED**
