# Hodgkin-Huxley Model
The Hodgkin-Huxley model is a model from 1952 that describes the action potential of a neuron. The model is computationally expensive but very accurate.

## The Equation
![image](https://user-images.githubusercontent.com/10747067/160758712-847df61b-4335-4aac-86f9-4ff7ee919075.png)
<!-- Latex: I = C_m\frac{dV_m}{dt} + g_K(V_m - V_K) + g_{Na}(V_m - V_{Na}) + g_l(V_m - V_l)) -->

|Symbol|Description|
|:----:|:---|
|![image](https://user-images.githubusercontent.com/10747067/160759401-c1f1d4e6-c9ba-4bd8-92c9-b720b54da93d.png)|The input current injected into the neuron.|
|![image](https://user-images.githubusercontent.com/10747067/160759479-d7f7b8a7-5270-4575-94ab-9553460b0a7d.png)|A constant. The capacitance of the neuron ("the amount of electric charge that must be added to an isolated conductor to raise its electric potential by one unit").|  
|![image](https://user-images.githubusercontent.com/10747067/160759613-dc439541-191b-4ccb-adfc-118435de2ccd.png)|The charge of the cell. Technically, the membrane potential which is the difference in electrical potential between the inside and outside of the neuron.|
|![image](https://user-images.githubusercontent.com/10747067/160759793-0cd4bff2-d385-48d2-8488-7d1af0fa9f0f.png)|A constant. The membrane potential at which the potassium channel has no effect (it's reversal potential).|
|![image](https://user-images.githubusercontent.com/10747067/160760170-d2d93c84-0ec3-443b-8ed7-f81c4ca28d85.png)|The conductance of the potassium channels (how much charge they can conduct).|
|![image](https://user-images.githubusercontent.com/10747067/160759837-60611f81-3ff9-453c-b8c1-80e647c33bd1.png)|A constant. The membrane potential at which the sodium channel has no effect (it's reversal potential).|
|![image](https://user-images.githubusercontent.com/10747067/160760210-65920fbc-b825-45c7-98d3-0495126a8311.png)|The conductance of the sodium channels (how much charge they can conduct).|
|![image](https://user-images.githubusercontent.com/10747067/160759903-f890a346-8ee5-4cf2-9195-167a96dde31d.png)|A constant. The membrane potential for which there is no general charge leakage.|
|![image](https://user-images.githubusercontent.com/10747067/160760050-f4fea714-c0ca-4c06-a4dc-bd80883a942c.png)|The conductance for general charge leakage (how much charge is leaked).|

##### An interpretation

The first term:  
The previous charge that the neuron had.

The second term:  
The amount of positive charge being brought in or pushed out through potassium ion channels where the difference in V determine whether charge is coming in or going out.

The third term:  
The amount of positive charge being brought in or pushed out through sodium ion channels.

The fourth term:  
The amount of positive charge being brought in or pushed out by non-ion channel means.
