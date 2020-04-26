Here I will finish my final project. 

To be more specific, I will do some r-process calculations with a constant entropy and a entropy generation calculation. I will try to analyse the importance of entropy. 
let's first compare the evolution of mass density and temperature.
### Compare the mass density and temperature
From these two graph, we know that the change of mass density and temperature in these two calculations is almost the same.

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/compare/compare%20density.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/compare/compare%20t9.png" width="350"/>
</center>

### Compare the entropy per nucleon
This created from the output files of these two calculations. From the graph we can see the entropy is 68/k when we keep the entropy constant, and with entropy generation one increase from 68/k to almost 80/k.
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/compare/compare%20entropy.png" width="450"/>
</center>

### **Compare the output abundances of this two calculation**

The left one is constant entropy, the right one is the calculation with entropy generation but without beta decay process. we cannot see more details about the abundances, but it is clear that both show the characteristic peaks of r-process abundances. 
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/Data/cst_s_abunds.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/Data/abunds_s_nobeta.png" width="350"/>
</center>

### More detail about the abundances
In order to know the detailed distribution of these two calculation, I plot those two to one graph. From the left, we can see there is a small difference in their distribution. And from the right plot, we can clearly see that in relatively light particles part,entropy generation calculation has a higher abundance ratio. However in relatively heavier elements part, the abundances of entropy generation calculation is lower than the constant entropy calculation. Which kindly make sense, because with entropy increase, the abundances distribution in entropy generation calculation should stay more on light particles to maintain the high entropy.
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/compare/two_abunds_full.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/compare/two_abunds_part.png" width="350"/>
</center>

### What's the constitutes of a constant entropy

Here I compute the detailed constitutes of the constant entropy(with high and low values) in a exponential model. This calculation start with NSE, the detailed evolutions can be seen from these two graphs 
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/Data/entropy-details.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/Data/low_entropy_details.png" width="350"/>
</center>

### What's the abundances of the calculation of a constant entropy with different values 

From these two graphs we can see, the left one has a high entropy value, its final abundances are dominated by light particles. And the right one with low entropy value, its abundances are dominated by heavier elements, almost no H and He particles to maintains a low entropy. 
<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/Data/high-entropy-abunds.png" width="350"/><img src="https://github.com/mengkel/CourseWork/blob/master/Data/low_entropy_abunds.png" width="350"/>
</center>

**All plots and movies can be found in [here](https://github.com/mengkel/CourseWork/tree/master/Data).**

