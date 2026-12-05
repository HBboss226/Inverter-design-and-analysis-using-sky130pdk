# Inverter-design-and-analysis-using-sky130pdk
### Design and Analysis of CMOS Inverter using the sky130 pdk and various open source tools
---

___Good day everyone. I hope we're all doing good. So my mentor got me started on VLSI and he told me to get started from teh hello world of ASIC design which as many of uss know is the inverter. I started with teh work of [D_curs](https://github.com/D-curs-D/Inverter-design-and-analysis-using-sky130pdk) and decided to try things a bit dofferently from him. I'd also appreciate suggestions and commenst from any adn everyone even with how basic a project this is. Since this is merely an expansion on teh original repo, in teh spirit of engineering, I won't reinvent teh wheel and only change things that need to be changed.___

---
This project has only one motive; that is to experiment with working of an inverter and understanding the parameters involved with it. The design will utilise the models that are present under the __skywater 130nm pdk__ and various open source tools such as, __Xschem__, __NGSPICE__, __MAGIC__, __Netgen__, etc.

The whole process starts with analysis of _NMOS_ and _PMOS_ devices, specifically the 1.8v standard models available inside the pdk to determine a common working W/L ratio. In the original repo, he derived values like ro, gm and go to get aspect ratios by matching the currents of the PMOS and NMOS. Instead of that, I used PSICE algorithms to determine the appropriate aspect ratio and I'll also explain why his ([D_curs](https://github.com/D-curs-D/Inverter-design-and-analysis-using-sky130pdk)) derived aspect ratio of 4 did not work in teh original repo. 

After this we start with the design of a CMOS inverter that includes schematic, measurement of various parameters like delays, noise margin, risetime, falltime, etc. This part would also act as a case study on __SPICE__ where we use it's programming capabilities to better our abilities in measurements of aforementioned parameters with teh use of algorithms for efficiency. We will also try out different configuratiosn adn consider different forms and types of inverters from single stage to multistage and compare all of them with teh high density inverter provided in teh skywater PDK

Then we will engage in the design a layout for our inverter in __magic layout editor__. Here, we will also explore the different layers available to the user and how we utilise them in a design and what it translates to in terms of a mask. Lastly, we compare the two netlists, that is the schematic and the layout one, which is popularly referred to as ___LVS___. Looking back now, the original maker of teh repo did a lot of work. props to him.

I will try to keep updating it as often as possible, as this first project is a primary resource for me to practice analog design, with the open source toolchain and definitely to keep a documentation that is easily understandable by anyone who later tries to practice it the same way. 

Let's see hwo this goes.

![Inverter Design and Analysis](./Images/inverter_intro_picture.png)

---

## Contents
- [1. Tool and PDK Setup](#1-Tools-and-PDK-setup)
- [2. Analysis of MOSFET models](#2-Analysis-of-MOSFET-models)
  - [2.1 General MOS analysis](#21-General-MOS-analysis)
  - [2.2 Strong 0 and Weak 1](#22-Strong-0-and-Weak-1)
  - [2.3 Weak 0 and Strong 1](#23-Weak-0-and-Strong-1)
- [3. CMOS Inverter Design and Analysis](#3-CMOS-Inverter-Design-and-Analysis)
  - [3.1 Why CMOS Circuits](#31-Why-CMOS-Circuits) 
  - [3.2 CMOS Inverter Analysis(Pre-Layout)](#32-CMOS-Inverter-Analysis-Pre-Layout)
    - [3.2.1 DC Analysis and Important design parameters](#321-DC-Analysis-and-Important-design-parameters)
    - [3.2.2 DC Parametric Analysis](#322-DC-Parametric-Analysis)

###### Section 1 has been referenced from [VSDOPEN21_BGR Readme file](https://github.com/D-curs-D/vsdopen2021_bgr/edit/main/README.md) Thanks [Kunal](https://github.com/kunalg123)!

## 1. Tools and PDK use
### 1.1 Tool and environment 
Unfortunately, I won't be explaining exactky how to setup the tools. You can look through teh original repo for how he installed his but I use IIC-OSIC-TOOLs on docker and use the GUI via my browser. My tool setup is pretty chaotic since I was scrmabling to get it installed but I encourage you to work out teh installation whichever is best for you, whether it be dual booting to get it working on linux or instaling like teh original repo. 

I don't know any method to get teh tools on mac but i will look and i'd be open to anyone's suggestions.


## 2. Analysis of MOSFET models

### 2.1 General MOS Analysis

In this section I start with our analysis of MOSFET models present in sky130 pdk. I would be using the 1.8v transistor models, but you can definitely use and experiment with other ones present there. below is the schematic I created in **Xschem**. I will also be providing some commentary here since a lot of things confused me here at first. 

___highly recommended to check out the tutorials of xschem [here](http://repo.hu/projects/xschem/xschem_man/xschem_man.html) and ngspice [here](http://ngspice.sourceforge.net/docs/ngspice-manual.pdf)___

![NMOS CHAR SCHEMATIC](./Images/NMOS_test/NMOS_schem.png)

You can also use a single code_shown file and like me save it all as a .raw in a specific directory like I did.

```
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.dc vgs 0 1.8 0.01 vds 0 1.8 0.2
.save all

.control
run
let id = -i(vds)
*The negative sign is so we can see the current in the positive x region
write /foss/designs/wave_data/nmos_test.raw 
* You can also change the directory it's saved to

plot id
*Loading teh saved vector adn plotting it directly to gaw usually doesn't render well unless I tweak the code a lot so I just plot it using ngspice
* Plus ngspice just looks better
.endc
```

With this code, you'll see it immediately plotted and have it saved so you can view it later with gaw or any application of your choice

The components used are:<br>
```nfet_01v8.sym``` - from xschem_sky130 library<br>
```vsource.sym``` - from xschem devices library<br>
```code_shown.sym``` - from xschem devices library<br>
```lab_pin``` - from the xschem devices library<br>
```gnd``` - from the xschem devices library<br>

The Vgs lab_pin is not exactly important but teh Vds is since that's what we use to label teh line of our Id current.

I used the above to plot the basic characteristic plots for an NMOS Transistor, That is ___Ids vs Vds___ and ___Ids vs Vgs___. To do that, just save the above circuit with the above mentioned specifications and component placement. After this just hit __Netlist__ then __Simulate__. ___ngspice___ would pop up and start doing the simulation based calculations. It will take time as all the libraries need to be called and attached to the simulation spice engine. Once that is done, you need to write a couple commands in the ngspice terminal:<br><br>
```display``` - This would display all the vectors available for plotting and printing.<br>
```setplot``` - This would list all the set of plots available for this simulation.<br>
_after this choose a plot by typing '''setplot <plot_name>'''. for example '''setplot tran1'''_<br>
```plot``` - to choose the vector to plot.<br>
_example : plot -vds#branch_<br><br>

Then you see the plot below, if you did a DC sweep on the __VGS__ source for different values of __VDS__:<br>
![Ids vs Vgs](./Images/NMOS_test/Id_vs_Vgs_Vds.png)<br><br>

This definitely shows us that the threshold value is between __600mV to 700mV__ and we will be using ___650mV___ for future calculations.
Similarly, when I sweep __VDS__ source for different values of __VGS__, I get the below plot:<br>

![Ids vs Vds](./Images/NMOS_test/Id_vs_Vds_Vgs.png)<br><br>

The code_shown to achieve this is: <br>

```
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.dc vds 0 1.8 0.01 vgs 0 1.8 0.2
.save all

.control
run
let id = -i(vds)
write /foss/designs/repo/nmos/Id_vs_Vds_Vgs.raw
* The negative sign is so we can see the current in the positive x region
plot id
.endc
```

Now the above two definitely looks like what the characteristics curves should, but now we need to choose a particular curve that we would do further analysis on. Since we're working with FETs that have a max of 1.8V, we'll go with the 1.8V curve. To do that, we just change the value of Vds source to 1.8 and then hit netlist, then simulate to simulate the circuit.<br>

![Ids vs Vgs for Vds = 1.8](./Images/NMOS_test/Id_vs_Vgs.png)

The code for this plot is shown below:
```
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.dc vgs 0 1.8 0.01
.save all

.control
run
let id = -i(vds)
write /foss/designs/repo/container/nmos/Id_vs_Vgs.raw
plot id
.endc
```


Below is a plot fo __Id__ vs __Vds__ characteristic of the NMOS.
![Vds plot](/Images/NMOS_test/Id_vs_Vds.png)

The code for this is:
```
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.dc vds 0 1.8 0.01
.save all

.control
run
let id = -i(vds)
write /foss/designs/repo/container/nmos/Id_vs_Vgs.raw
plot id
.endc
```


The original repo author also derived other graphs such as ro and gm plots which are helpful to visualise the characteristics of a mosfet but would ultimately not be important in our design of a typical digital inverter. Nevertheless, it wouldn't do any harm to look at them. Feel free to go through teh procedure, code adn plots for getting teh gm and ro plots ![here](./others)


At this point, teh original author used values he obtained from the various characteristics plots of teh NMOS he had gotten to estimate an ideal current of 317 microamps to achieve a threshold voltage of 0.9V to maximise noise margins for teh NMOS. he then changed and experimented with the width of a PMOS to see what aspect ratio would source the same amount of current that the NMOS would sink and got an aspect ratio of 4:1 to get a deviation of 5 microamps apart. Pretty decent.

It however did not work because in testing teh two switches independently, he did not prempt teh dynamic interactions, switching ability and unique behaviour of the two. 

With that in mind. I built the inverter in its entirety and use a SPICE algorithm to test for the best aspect ratio in steps and have it displayed in teh ngspice terminal as well as plotted to view teh dynamic behaviour.


All teh above tests can also be done with a PMOS and with the exact same code except for the inversion of i(vds). We assign it to id straight instead of -i(vds). 

![pfet test bench](./Images/pfet_test_ckt.png)<br>


### 2.2 Strong 0 and Weak 1
To explain what the title means, look at teh grpah below,<br><br>
![NMOS as inverter](./Images/sw/s0w1.png)<br>

You can see that, when a square wave is applied to the input of NMOS, when it is __LOW(0V)__, the output goes to __HIGH(1.8V)__. But when the input is __HIGH(1.8V)__, the output goes to a value that is much larger than 0V. This is due to the fact that when Vgs is 1.8V, the NMOS is in linear region. This is where the MOSFET acts as a voltage controlled resistor (and for our uses, that is very bad). At this point, the output is connected to a Voltage Divider Configuration. That is the output takes the value which is defined by the voltage across the dynamic resistance of the mosfet. Hence, ___NMOS is able to transmit STRONG 0, but not a STRONG 1. So NMOS is Strong 0 but a Weak 1___<br><br>

The schematic to set this up is shown below:
![NMOS weak Zero](./Images/sw/s0w1sch.png)<br><br>

Worry not, teh reason for this setup will be explain in the CMOS section.

And teh code for it is:
```
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.tran 100ps 12ns
.save all
.control
run
write /foss/designs/repo/container/nmos/s0w1.raw
plot vout vin
.endc
```
### 2.3 Weak 0 and Strong 1
The case is very similar with teh pmos<br><br>
![PMOS as inverter](./Images/sw/s1w0sch.png)<br>

Here, I actually tested two different PMOS to show how weak the PMOS is at driving current as opposed to teh NMOS. As you can see from teh diagram below where the red is the input. Teh blue line which is the output from teh PMOS with a width of 1 has a much weaker drive than the range line which has a width of 4. Of course, drivings trength is not all that matters in an inverter as it would also unnecessarily consume power when it is not needed. But from this, we can see that to mirrro the same strength that teh NMOS has, we owuld need a wider PMOS. <br>

![PMOS weak One](./Images/sw/s1w0.png)<br><br>

```
.lib /foss/pdks/sky130A/libs.tech/ngspice/sky130.lib.spice tt
.tran 100ps 12ns
.save all
.control
run
write /foss/designs/repo/container/nmos/s1w0.raw
plot vin vo_1 vo_4
.endc
```

The reasoning is the same as the previous section<br><br>

___Hence, neither NMOS nor PMOS would make a great inverter on their own. So a plethora of configurations were taken into account, but at the last, only one stands as the most popular format of circuit design using mosfets. It is referred to as a CMOS configuration___

---

## 3. CMOS Inverter Design and Analysis
### 3.1 Why CMOS Circuits

An interesting obseration was made in the previous section, where we realised that neither NMOS nor PMOS can be used for design that can produce either values, HIGH and LOW. But another thing that is worth notice is how they complement each other. This is what gave rise to an idea of attaching them together. Since, __PMOS__ is a __Strong 1__, we put it between VDD and Vout and __NMOS__ being a __STRONG 0__, it is placed between Vout and GND. This way, either can act as a load to the other transistor, since __both are never ON together__ (At least under regular conditions). The configuration looks like what we have below. This is referred to as __Complimentary Metal Oxide Semiconductor__(CMOS) Configuration and it also represents the simplest circuit known as the __CMOS Inverter__.<br><br>
![CMOS Inverter](./Images/cmos/cmossch.png)<br>

It is also the reason for teh configuration of out strong and weak 0 and 1 tests. Looking at teh test circuits, we use a capacitor to simulate the load that the inverter is driving (simulating the next transistor that the inverter is most typically driving). When testing the NMOS, we simulate the PMOS exactly how we want it, which is a pull-up resistor that pulls the output (the voltage across the capacitor) high when the NMOs is off and in teh strong zero weak one test, we switched the positioning and let the resistor be teh pull down resistor when teh PMOS is off.

As you might have guessed, the CMOS invertere is split into two parts, the upper one referred to as a __pull up network__ and the lower half as a __pull down network__. The former consists of P-channel MOSFETs and later N-Channel MOSFETs. Reason is simple. As one transistor is one, another is off. This eliminates the issue of an resistive path to the ground and hence, no voltage division occurs(At least not a significant one). This way, one can easily achieve a Strong High and a Strong LOW from the same network. __PULL UP__ is what offers a low resistance path to the VDD and __PULL DOWN__ is what offers a low resistance path the GND.

![pun_pdn](./Images/cmos/pun_pdn.png)<br>

### 3.2 CMOS Inverter Analysis Pre-Layout

Before, I start with the CMOS inverter,  I believe it is worth mentioning what an Inverter is. Inverter is something that inverts. In electronics it is very popularly explained as something that performs the __NOT__ logic, that is complements the input. So a __HIGH(1.8V)__ becomes __LOW(0V)__ and vice versa. Ideally, the output follows the input and there is no delay or propogation issues of the circuit. But in reality, an inverter can be a real piece of work. It can have serveral isseus like how fast can it react to the changes in the input, how much load can it tolerate before it's output breaks and so many more including noise, bandwidth, etc.

All these parameters are what will always plague any analog design or design with transistor in general. Hence, with inverter many like to explore them all. So it justifies why Inverter is referred to as ___Hello World! of transistor level design___. And yes, everyone calls it that now. So in this section that took me aeons to reach to, we finally start with all the important analysis and parameters to be evaluated for an Inverter. I first start with a schematic diagram, then I evaluate all the parameters, that is, measuring them, experimentin with them and reaching a conclusive value and Finally reach a schematic circuit that is capable of things we lay down at the beginning.

The general design and arrangement of teh inverter has alrady been shown. The real work comes with our algorithmic estimation of the ratio of well, aspect ratios between teh two mosfets.

#### 3.2.1 DC Analysis and Important design parameters

DC analysis would be used to plot a Voltage Transfer Characteristics (VTC) curve for the circuit. It will sweep the value of Vin from high to low to determine the  working of circuit with respect to different voltage levels in the input. The following plot is observed when simulated :<br>
![cmos inverter vtc](./Images/cmos_inv_dc_anal.png)

A voltage transfer characteristics paints a plot that shows the behavior of a device when it's input is changed(full swing). It shows what happens to the output as input changes. In our case, for an inverter we can see a plot that is like a square wave(non ideal), that changes it's nature around 0.75 volts of input. So one can say that there are like 3 regions in the VTC curve, the portion where output is high, the place of transistion and the one where the output goes low. But actually there are __five regions of operation__ and they are based on the working of inverter constituents, that is the NMOS and the PMOS transistors with respect to the change in the input potential. <br>
![inverter-operating-regions](https://user-images.githubusercontent.com/43693407/143764318-d0893545-f47c-44b8-a27c-8de8bc4f0759.jpg)

One can solve for them using the equations for individual transistors. Now it is time to talk about the important parameters of this device that are based off it's VTC curve.
- __VOH__ - Maximum output voltage when it is logic _'1'_.
- __VOL__ - Minimun output voltage when it is logic _'0'_.
- __VIH__ - Maximum input voltage that can be interpreted as logic _'0'_.
- __VIL__ - Minimum input voltage that can be interpreted as logic _'1'_.
- __Vth__ - Inverter Threshold voltage

Above five are critical for an Inverter and can be seen on the __VTC__ curve of an inverter. One thing to point out now would be,
<p align=center><i><b>Vth should be at a value of VDD/2 for maximum noise margins</b></i></p> 

And I tried to do that with our calculated inverter values at __l=300nm__ but guess what! It did not work at all. I know there has to be a reason for it, which I will try to investigate further, but as of now, I changed the device parameters to get __Vth__ close to the values __Vdd/2__. Now our __NMOS has S = 1.05/0.15__ and __PMOS has S = 2.1/0.15__. Below is it's simulation result using the same testbench.<br>
![cmos_inv_vtc_150](./Images/cmos_inv_vtc_150.png)<br><br>

__VOH__ and __VOL__ are easy to determine as they are your aboslute values. In our case it is __1.8V__ and __0V__ respectively. For __Vih__ and __Vil__, we have another method. At __Vin__ = __VIH__, NMOS is in Saturation region and PMOS in Linear; while when __Vin__ = __VIL__, NMOS is in Linear and PMOS in Saturation. Another interesting thing about these points is that, _these are the points on the curve, when the magnitude of slope = 1_. So we can use ```measure``` commands to find them on the plot. In the plot shown below, look at the points that are at the intersection of the vout curve and the blue vertical line. These are our __VIH__ and __VIL__.<br>
![cmos_inv_vih_vil_plot](./Images/cmos_inv_vih_vil_plot.png)<br><br>

And to calculate them, we use ```.meas``` statement with apt instructions. The result is down below.<br>
![cmos_inv_vih_vil_val](./Images/cmos_inv_vih_vil_val.png)<br><br>

Look at the commands used carefully. The first lines declares a function, that I have used to see at what region is the derivative of Vout with respect to Vin greater than or equal to one. This has no significance other than visualizing what region is the one where transition occurs. After this I set the plot to dc1, which is the identifier for the first dc analysis done for the netlist. Then it was just plotting them all and using the measure statements to determine the values necessary.

Let's summarize the values obtained :
| Voltage | Value |
|---------|-------|
| Vth_inv | 0.87V |
|   VOH   | 1.8V  |
|   VOL   |  0V   |
|   VIH   | 0.98V |
|   VIL   | 0.74V |

Now all the basic defining characteristics of an inverter are done. So we can find a couple more things and then proceed towards the transient analysis. Next is __Noise Margins__. Noise margins are defined as the range of values for which the device can work noise free or with high resistance to noise. This is an important parameter for digital circuits, since they work with a set of specific values(2 for binary systems), so it becomes crucial to know what values of the voltages can it sustain for each value. This range is also referred to as __Noise Immunity__. There are two such values of Noise margins for a binary system:<br>
<b>NML(Noise Margin for Low) - VIL - VOL</b><br>
<b>NMH(Noise Margin for HIGH) - VOH - VIH</b><br>

So for our calculated values, the device would have, __NML = 0.74V__ and __NML = 0.82V__.

Now, they aren't equal. But if we were to take some more effort to get the values of Vth closet to Vdd/2 (0.9V), then we can get NML = NMH. But for our case they are close enough. Then a last parameter that is crucial for any design is the power it consumes. The __Power Dissipation__ of our inverter is given by __P = Vout * Id__, where Id is the drain current. I think I have not added a plot of the drain current yet. So let's do that below and calculate the power consumption of our inverter.<br>
![cmos_inv_curr_plot](./Images/cmos_inv_curr_plot.png)<br>
![cmos_inv_pdiss](./Images/cmos_inv_pdiss.png)<br><br>

Hence, the total __Power Dissipation = 5.55u Watts__ for our device. Also, notice how current only spikes up when the transistion occurs. This region is referred to as __transition region__ and it's width is given by __(VIH - VIL) = 0.24V__. So there is almost __0 watts of power consumed!!!__ when the device is at __VOH__ or __VOL__, that is power only consumed when switching between states.


#### 3.2.2 DC Parametric Analysis
Now, let's analyse the inverter with variations in it's design parameters, like __Width(W)__, __VDD__ and __Cload__. To write a parametric sweep, we have to write a script inside our netlist. Let's proceed.

__(A) VDD supply variations__<br>
I have added the following script inside the spice netlist for out inv_testbench.<br>
```
.control

let supply = 1.8
alter Vdd = supply
	let VDD_start = 0
	dowhile VDD_start < 6
	  dc Vin 0 1.8 1m
	  let supply = supply - 0.3
	  alter Vdd = supply
	  let VDD_start = VDD_start + 1
  end
plot dc1.vout vs vin dc2.vout vs vin dc3.vout vs vin dc4.vout vs vin dc5.vout vs vin dc6.vout vs vin xlabel "Vin(V)" ylabel "Vout(V)" title "Inverter VTC with vdd variations"

.endc
```
<br>

The above ```control``` block would _sweep_ vdd from __1.8V__ and __0.3V__ in steps of __0.3V__, in __ngspice__ and do dc analysis for all of them. The below is the plot for the this [netlist](./xschem%20files/simulations/inv_dc_supply_variations.spice) <br><br>
![cmos_inv_vdd_variations](./Images/cmos_inv_vdd_variations.png)
