### Calculation

As usual, I ran the calculation use nucnet-tools-code. I first went to single_zone directory and set WN_USER by typing **export WN_USER=1**, and compiling by the command **./project_make**. Then run the calculation by **./single_zone_network @chunk.rsp**. These files can be find [here](https://github.com/mengkel/Chunk/tree/master/calculation). By adjusting the .rsp file, I can set different parameters. I ran four similar calculations--no-thermo-no-sdot; no-thermo-with-sdot; with-thermo-no-sdot; with-thermo-with-sdot. 

### Model Background

This calculation model is more likely happening at neutron star merging process(in the tidal tail part). When materials are out of the control by gravity of those two neutron star, they are going to spread out with a high pressure(which is previously balancing the gravity). It starts at a very high temperature, but it will cools down very fast. So, it shoots down to very neutron rich, to the neutron drip line. And the beta decay is very fast, so using up the neutron very fast.

### Compare t9 and mass fraction of n 

At first, I notice that the results of calculations without thermo-evolver will be 5x to 6x faster than with thermo-evolver. And their final results are exactly same. So that means we can speed our calculation by set the thermo-evolver false. Then, mainly because these four calculations gave me two results, so I will compare the results of with sdot and without sdot calculations.

<center class="half">
  <img src="https://github.com/mengkel/Chunk/blob/master/results/t9-0.5s.png" width="350"/><img src="https://github.com/mengkel/Chunk/blob/master/results/mass_density_n.png" width="350"/>
</center>

From the left figure, we can see the temperature decrease fastly in the very beginning. and the calculation with entropy generation has a relatively high temperature later. BUt the blue curve shows a temperature increase between 0.6-1 second. That's a really interesting point, we will discuss it later.

From the right figure, we can see the blue curve,due to the fast dropping of temperature, r-process happen faster, and also the beta decay happen faster. If you do have entropy generation, the temperature is a little bit higher, the r-process path is less neutron rich, and the beta decay rates are slower, so the r-process nucleosynthesis is also slower. That is why the entropy generation calculation with high temperature depleting neutrons slower than the other one.

### The evolution of entropy constitutes

Typically, in low entropy, particles are dominated by non-relativistic particles (baryons electrons); in high entropy, particles are dominated by relativistic particles(photons). And photons are always relativistic while baryons are non-relativistic. As for electron, they can be relativistic in high T and non-relativistic at low T. When the energy is around half MeV (t9 > 5),electrons can be shift from relativistic to non-relativistic. 

<center class="half">
  <img src="https://github.com/mengkel/Chunk/blob/master/results/entropy-time.png" width="450"/>
</center>     

From the figure above, we could see the entropy change of different kinds of particles. Entropy shift from baryons to electrons and photons rapidly when temperature fastly decreasing. So that means more non-relativistic particles change to relativistic particles. As we know, in non-relativistic case <img src="http://chart.googleapis.com/chart?cht=tx&chl= \rho \propto T^{3/2}" style="border:none;"> and in relativistic case <img src="http://chart.googleapis.com/chart?cht=tx&chl= \rho \propto T^3" style="border:none;">. So let's see the relation of mass density and temperature.

### The relation of Mass density and temperature 

<center class="half">
  <img src="https://github.com/mengkel/Chunk/blob/master/results/logT-logrho.png" width="450"/>
</center> 
 
I need a little more time to understand this figure.

### Final Abundance

Now,let's see the final abundance of this calculation.I also compared the entropy generation and constant entropy calculations.

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/chunk/abunds.png" width="450"/>
</center>  

We can see a clear difference in these two calculations. With a high entropy, the abundances will more stay at middle mass elements while low entropy environment particles prefer to live in high mass region to keep a relatively low entropy. One more thing to notice here is lot of particles are extremely neutron rich (A=273,274). So it's time to add fission to my calculation.

### Compare abundance with fission and without fission calculation 
In order to make the fission nuclei abundant enough during the calculation, I change the rsp file to make it more neutron rich(Ye=0.05). Then I need to create a fission network. I followed my advisor's [post](https://sourceforge.net/u/mbradle/blog/2018/11/adding-fission-to-an-r-process-calculation/).When I finish this step:

**../libnucnet/print_valid_reactions net_with_fission.xml "" "[source[contains(.,'fission')]]"**

I then started to run the calculation, at begin, I can not see any difference of these two calculation, but then when I limit the nuc_xpath to 273, I got a clear difference in their abundance.

<center class="half">
  <img src="https://github.com/mengkel/CourseWork/blob/master/fission/compare_fission.png" width="450"/>
</center>  

From this figure, we know that if no fission in my calculation,lots of nuclei will go to a very high mass region and then wait for beta decay. However, if we include fission, the high mass nuclei will fission spontaneously or induced by neutron emission. So, we can see more and more nuclei are middle mass particles.

As for the reason why our initial calculation did not work, I first created my fission network including fission nuclei (89,273) and (90,284). The closed shell is at N = 184, so (90,284) was not on the closed shell.  The r-process path got stuck at the closed shell at Z = 90, A = 274 because the temperature stayed high, so the Z = 90 nuclei did not fission.  The Z = 89, A = 273 had beta decay faster than fission, so they hardly fissioned at all.  By making Z = 89, A = 273 the top of the network, we prevented the Z = 89, A = 273 nuclei from beta decaying. They had to fission. That's the reason we can see the clear fission results finally. 

I also made a movie to show the abundance during the calculation.
From this [movie](https://github.com/mengkel/CourseWork/blob/master/fission/chunk-no-fission.mp4) we can see the abundance evolution without fission, while this [movie](https://github.com/mengkel/CourseWork/blob/master/fission/chunk-with-fission.mp4) show the fission.

