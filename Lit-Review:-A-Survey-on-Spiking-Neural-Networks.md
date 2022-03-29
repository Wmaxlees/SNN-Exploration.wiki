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
#### Hodgkin-Huxley model
Original mathematical model of a neuron. Computationally expensive but very accurate.

![image](https://user-images.githubusercontent.com/10747067/160701217-fa000527-d38d-4c41-bb7d-7cd7a1fbf027.png)
[source](https://en.wikipedia.org/wiki/Hodgkin%E2%80%93Huxley_model)

#### Leaky Integrate-and-Fire (LIF)
The Leaky Integrate-and-Fire model is much more commonly used. Makes some simplifications over the Hodgkin-Huxley model. Specifically, rather than modeling the ion channels in a biological neuron to accurately calculate the cell's charge, it approximates them.

![image](https://user-images.githubusercontent.com/10747067/160702004-b598d763-139d-41d7-b0d2-4813e5203241.png)
[source](https://en.wikipedia.org/wiki/Biological_neuron_model#Leaky_integrate-and-fire)

**TO BE CONTINUED**
