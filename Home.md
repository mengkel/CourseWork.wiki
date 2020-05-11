Here I will finish my final project and keep update until I fully understand this concept. 

To be more specific, I will do some r-process calculations with a constant entropy and a entropy generation calculation. I will try to analyse the importance of entropy. 
let's first compare the evolution of mass density and temperature.
### Compare the mass density and temperature
From these two graph, we know that the change of mass density in these two calculations is almost the same. Decrease exponentially in the first 0.035 second, and then falls down smoothly. As for the temperature,these two calculation have the same decrease pattern, but the one with energy generation has a slightly high temperature.

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/compare_mass.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/correction/compare_t9.png" width="350"/>
</center>

### Compare the entropy per nucleon
From this graph we can see that the entropy without entropy generation is indeed a  constant line while the other one ascents from 7.2 to 13.2. This obvious increase in entropy is due to the binding energy released to the system and nucleosynthesis reactions, when the system reaches NSE, the entropy keeps in a constant number.  
<center>
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/compare_entropy.png" width="450"/>
</center>

### **Compare the output abundances of this two calculation**

From the figure below we can see the different abundance distribution in these two calculations. The blue curve indicates the abundance of a constant entropy calculation, almost no light particles (say Hydrogen and Helium) appearing to keep the system in a low entropy environment. Also we notice that there are very massive particles (A > 200) in constant entropy calculation which is missed in entropy generation calculation.
 
In entropy generation calculation, there are lots of Hydrogen and Helium particles which are not captured by neutron to maintain the high entropy environment, and the abundances with atomic number between 80 to 140 is apparently higher than the results in constant entropy calculation, which kindly makes sense because plenty of middle mass particles distribution is a good way to keep in a relatively higher entropy. 

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/compare_abunds.png" width="450"/>
</center>

### What if I decrease the initial entropy

In order to know how important the initial entropy is, I choose to change the initial mass density which in turn leads to the change of initial entropy. What I did is double the initial mass density <img src="http://chart.googleapis.com/chart?cht=tx&chl= \rho_0" style="border:none;"> and <img src="http://chart.googleapis.com/chart?cht=tx&chl= \rho_1" style="border:none;">, then 10 times the initial mass density <img src="http://chart.googleapis.com/chart?cht=tx&chl= \rho_0" style="border:none;"> and <img src="http://chart.googleapis.com/chart?cht=tx&chl= \rho_1" style="border:none;">. The following is the output entropy change and abundances change.

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/rho2_entropy.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/correction/rho10_s.png" width="350"/>
</center>

From these two figure, the left one in double initial mass density while the right one is 10 times initial mas density.Here we can see the initial entropy indeed from 7.2/k decrease to 5.8/k and then to 4.3/k. And from the  x axis, we know that the left one spends 1.5 second to reach NSE,while the right one with lower entropy spends almost 3 second to get the NSE. 

Then, lets see the change of final abundance
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/rho2_abs.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/correction/rho10_abs.png" width="350"/>
</center>

Similarly, the left one is double and the right one is 10 times the initial mass density. The abundances distribution have an obvious shift from light particles to heavier particles. For now, I am interested in comparing the entropy generation calculation with different initial entropy.

### Compare entropy generation calculation

I first prefer to compare the temperature and entropy change rate.
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/three-t9.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/correction/three-s.png" width="350"/>
</center>

From the left one, we know the temperature change rate increase with initial mass density increase and finally stay at a relatively high temperature state. However, the entropy change rate goes down with initial mass density increase. Which is reasonable due to the reason that <img src="http://chart.googleapis.com/chart?cht=tx&chl= \frac{d(s/k)}{dt}=\frac{1}{kT}\frac{dq}{dt}" style="border:none;">. And also <img src="http://chart.googleapis.com/chart?cht=tx&chl= \frac{dq}{dt}=\frac{-3x^2\sigma T^4}{\rho_0 N_A R_0}" style="border:none;">.In the same time, if T is larger, the entropy change rate would be larger.  
 
Besides, I notice that with a higher initial entropy, it takes less time to reach the NSE.

Now let's look at the final abundance distribution with entropy generation but different initial entropy. Mainly because the difference of abundance with atomic larger than 100 is not so clear, so I will compare the abundances with mass number less than 100. 

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/three-abs-part.png" width="450"/>
</center>

From this figure, we can clearly see the abundance shift from light particle to heavier particles with initial entropy falling down.

### Mass fraction of light particles n,p,he4
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/correction/two%20in%20one.png" width="450"/>
</center>

### What's the constitutes of a constant entropy

Here I compute the detailed constitutes of the constant entropy(with high and low values) in a exponential model. This calculation start with NSE, the detailed evolutions can be seen from these two graphs 
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/Data/entropy-68-ye-0.2.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/Data/entropy-1-ye-0.2.png" width="350"/>
</center>

### What's the abundances of the calculation of a constant entropy with different values 

From these two graphs we can see, the left one has a high entropy value, its final abundances are dominated by light particles. And the right one with low entropy value, its abundances are dominated by heavier elements, almost no H and He particles to maintains a low entropy. 
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/compare/compare_abunda.png" width="450"/>
</center>

**All plots and movies can be found in [here](https://github.com/mengkel/CourseWork/tree/master/Data).**

