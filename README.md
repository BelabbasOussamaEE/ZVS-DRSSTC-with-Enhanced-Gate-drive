Driving a Tesla Coil Using the Well-Known Mazzilli Driver , but with enhanced gate drive and higher input voltage 

In this project we strive to design and implement a Tesla coil driver circuit based on the well-known Mazzilli ZVS driver, with an improved gate drive stage that could handle the high switching frequencies required to run a Tesla coil.


An important requirement was that it can be constructed using a small number of easily obtainable parts. One that is much simpler than the usual halfbridge topology. 

The easiest solution was to just use a gate driver IC exactly as demonstrated by Piernas in this Hackaday.io page : https://hackaday.io/project/162935-piernass-fast-zvs-mazzilli-driver

But because we could not find any gate drive ICs in our university's stock that day , we decided to look for alternatives on the High Voltage Forums , and we came across this solution by @davenki : 
<img width="1662" height="913" alt="image" src="https://github.com/user-attachments/assets/585a2421-00b3-4564-a5cb-36139858ea59" />
https://highvoltageforum.net/index.php?topic=3057.msg21792#msg21792

The basic idea is to use a class AB power amplifier to increase the gate drive current and reduce fall/rise times of the gate voltage. We decided to only leave the very bare minimum of components for this circuit to stay operational, and we came up with the following schematic : 

<img width="1829" height="761" alt="image" src="https://github.com/user-attachments/assets/790213b9-fcd5-4594-8faa-720daf19dece" />

And we have made sure to compare this circuit's performance to that of the standard resistive gate drive used in the unmodified circuit :
<img width="1657" height="723" alt="image" src="https://github.com/user-attachments/assets/c81a8b17-5465-446b-b0e6-d40483735f87" />

When U2's drain is high, D2 is off, and the 227.5 Ω pulls the base up to 19 V. Q1 turns on and charges U1's gate.
When U2's drain falls, D2 conducts and drags the base down through R7. Q1 turns off and Q3 turns on, discharging the gate.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/94eb9ab2-e6d8-4987-a663-b2092ce77b31" />

And because Q3 can never drag Vgs_U1 lower than [Vf(D2) + Vds(on)_U2 + Vbe(Q3) ] = [0.8 + Vds(on)_U2 + 0.7 ] = Vds(on) + 1.5V, as seen in the above illustration (voltage at the emitter of Q3) ( we decided to add D4 and C4 to shift the entire gate waveform down by 4.7V (once C4 is charged to 4.7V , D4 conducts and C4 starts acting like a constant voltage source).
This is needed due to the Q3 requiring at least 0.7V across its emitter and base to stay on and keep pulling charge out of U1's gate.
And this is why the supply voltage is 19V, to compensate for that shift, if it were 12V only, the gate voltage would not surpass 6.6V.

We start by comparing the Vgs waveforms in both designs : 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b6861f7a-bf51-4b0c-b9b0-3150cc9cb638" />
At the operating frequency of about 150kHz, the improved design beats the standard one in terms of rise times, this margin will only grow as the frequency increases, until reaching a point where the standard drive fails to hold the gate above Vthreshold for enough time.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/927307fa-0dd6-44fe-9e3c-f0ff54834ee8" />

Decreasing the pullup resistor value (227.5ohm) decreases the rise time (due to increased base drive current) but also increases that resistor's power dissipation . Using LTspice we iteratively changed R_pullup until we found that 227.5ohms only dissipated about 0.16W per resistor in the parallel combination , while allowing Vgs to rise to Vgs=10V within about 140ns (Rds(on) is rated at 10V)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5150e6d2-c272-4eac-9f48-0b6f76b00ca5" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fb29f133-2085-4105-b765-3c88fe56aa13" />

With the coupling set to zero , the primary coil oscillates at about 153kHz , call this Fp , the frequency of the primary oscillator.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cc26ff0e-3853-455b-94c9-128dabf9c5f8" />

The quarter wave resonance of the secondary coil is Fs = 153.4kHz (measured in the tesla coil resonator repo).

By adding the secondary coil back (coupling about 0.244), we obtain a coupled oscillator, and the ZVS driver picks a pole to oscillate at .
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3e81a6ef-fba7-4f56-91a2-496dbfa3c1e3" />

In this simulation the oscillator chose the lower pole . The upper and lower poles (in the ideal lossless case where secondary side resistance = 0) can be found by the following formula : 

<img width="2007" height="391" alt="image" src="https://github.com/user-attachments/assets/44451b2c-fca7-4b03-a4c7-6dcbc83574ed" />


Changing the secondary side loading changes the frequency 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/595813d4-f487-4948-8256-7be0f1938066" />

After changing the height of the primary coil and the primary side capacitance (C<sub>p</sub> = 235 nF), we compute the inductive parameters of the system using a MATLAB and C++ script : 

<img width="661" height="285" alt="image" src="https://github.com/user-attachments/assets/9f22a9d4-f38b-4715-9170-98247f71f004" />


Knowing that k = 0.304, C<sub>p</sub> = 235 nF and L<sub>p</sub> = 3.15 µH, we first compute the primary resonance:

<img width="2395" height="353" alt="eq_fp" src="https://github.com/user-attachments/assets/4a55f483-257f-4472-970f-c510d552b120" />

Then, knowing that F<sub>s</sub> = 153.4 kHz, we get:

<img width="1330" height="313" alt="eq_rho" src="https://github.com/user-attachments/assets/79f0311f-5dc8-4998-a175-7cb72376ff35" />

and the predicted upper and lower poles are:

| Pole  | Predicted | Measured  | Difference |
|-------|-----------|-----------|------------|
| Lower | 143.6 kHz | 142.6 kHz | +0.7 %     |
| Upper | 207.4 kHz | 206.7 kHz | +0.3 %     |

<img width="1080" height="1238" alt="gh" src="https://github.com/user-attachments/assets/e9c5aef5-e385-4645-9f8c-90689c38cca3" />
<img width="707" height="1280" alt="fg" src="https://github.com/user-attachments/assets/6dee0fa0-4f37-405b-a05a-1793869544fc" />

The small error may be attributed to Fp, because removing the secondary coil and measuring the driver's frequency is always more accurate than computing it ,(The Mazzili driver oscillates at a slightly different frequency than omega0 if the inductive chokes are not very large compared to the primary's inductance, and also due to the stray inductances in the system)

The driver initially started oscillating at the lower pole (powered only by 19V source), but as soon as the DC source was turned on , the driver jumped to the upper pole due to the arc loading the secondary coil, causing the arc to disappear. To get the best arc output, the operating frequency of the driver must be as close as possible to Fs.

A good tuning strategy is to make the upper pole as close as possible to Fs, because the driver usually locks onto the upper one when the secondary gets loaded by an arc, as observed by forum members in the thread mentioned above.


////////////////////
Now that the simulation validated the proposed schematic , we move to the prototyping phase : 

We start by mounting the MOSFETs onto their corresponding heatsinks using thermal paste, and soldering the 1k pull down resistors across the gates and sources, along with the 18V bidirectional Zener clamp across the same two terminals.
<img width="2560" height="1920" alt="photo_24_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/a2c943ea-1653-4d18-8bf9-c290719d58c8" />

We then assemble the wooden casing of the driver, solder the chokes and the terminal blocks :
<img width="2560" height="1920" alt="photo_8_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/c936d689-6f83-413b-884c-e361956bb44c" />

Then we proceed by soldering twisted pairs to the gate source terminals, and to the cathodes of the feedback diodes (UF4007) , the pairs are necessary to reduce the stray inductance in the gate loops, that may cause ringing and overshoots in the gate voltages.(Notice that we did not add the 2.7ohm series gate resistors).
<img width="2560" height="1920" alt="photo_7_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/e811f844-86af-4b79-9564-7c581ccfe25c" />

Then we start assembling the gate drive circuit on a breadboard 
<img width="1920" height="2560" alt="photo_10_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/6aa3ad94-4357-4ad5-ab47-c09e170455a1" />

The circuit is tested by connecting an LC tank across the drains , with C = 1uF and L = 8uH for an oscillation frequency of about 55kHz,
The gate waveforms are shown below :

-Gate waveform with only the 19V adapter providing power 
<img width="2560" height="1436" alt="photo_5_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/06eda213-ea5d-412e-a191-2db05abea4bc" />

-Gate waveform with the DC source being turned on (filtered the output of the full bridge rectifier)
<img width="2560" height="1436" alt="photo_4_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/3d63f16b-0ddc-4fb7-8b58-a047e1c7db2e" />
The overshoots happen due to the unaccounted for stray inductances in the breadboard and wires.

Now that the circuit is working , we can finally solder the components on a perfboard and connect it to the inverter :
<img width="2560" height="1920" alt="photo_16_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/570dfffa-ba1b-4b02-9693-c0a0696c180c" />
<img width="2560" height="1920" alt="photo_20_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/1aaf7eea-d57a-43aa-b0d1-d3bfaee70f03" />
<img width="2560" height="1920" alt="photo_19_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/1cb9491c-c5d5-497c-bfa6-314a3872780d" />

Photos of the semi-finalized build are shown below :
<img width="2560" height="1920" alt="photo_21_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/c7c5eb40-868d-495d-9972-585daecde939" />
<img width="1920" height="2560" alt="photo_22_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/c5b2e543-733f-440e-a572-7d46e0df6e5d" />

We form a parallel resonant capacitor bank by soldering two 470nF 250V capacitors in series, then adding 4X 10nF 1600V capacitors in parallel with that series combination , yielding a total capacitance of 268.6nF .
<img width="1920" height="2560" alt="photo_13_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/9aebeb15-ac62-4ec0-b462-8b59b2dff867" />
<img width="960" height="1280" alt="photo_12_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/16c3e75a-17ca-4355-825d-e4be04d3ff56" />

And we now assemble the final system (yes in this revision , we were still using the breadboard):
<img width="1080" height="2400" alt="photo_2026-12-30_03-22-53" src="https://github.com/user-attachments/assets/3797dc5e-0273-46d3-9eb9-adcd0c1b2241" />
<img width="960" height="1280" alt="photo_2026-12-30_03-28-40" src="https://github.com/user-attachments/assets/96c63953-55c6-41c4-b4f3-7177d52fc318" />


Demonstrations : 

Wireless energy demo : https://youtu.be/qqPsEMmhQsM.

Tesla coil demo : https://youtube.com/shorts/eo-2LRAaB9U?feature=share.

Collaborators :
@yacine-abd11 : 
                 
                - Designed the layout for the gate drive circuit.

                - Assembled and soldered the perfboard prototype.
                
                - Helped in the recording of the gate waveforms for the breadboard prototype.
                

@idir456 :

           - Co-designed the improved gate drive circuit.
Driving a Tesla Coil Using the Well-Known Mazzilli Driver , but with enhanced gate drive and higher input voltage 

In this project we strive to design and implement a Tesla coil driver circuit based on the well-known Mazzilli ZVS driver, with an improved gate drive stage that could handle the high switching frequencies required to run a Tesla coil.


An important requirement was that it can be constructed using a small number of easily obtainable parts. One that is much simpler than the usual halfbridge topology. 

The easiest solution was to just use a gate driver IC exactly as demonstrated by Piernas in this Hackaday.io page : https://hackaday.io/project/162935-piernass-fast-zvs-mazzilli-driver

But because we could not find any gate drive ICs in our university's stock that day , we decided to look for alternatives on the High Voltage Forums , and we came across this solution by @davenki : 
<img width="1662" height="913" alt="image" src="https://github.com/user-attachments/assets/585a2421-00b3-4564-a5cb-36139858ea59" />
https://highvoltageforum.net/index.php?topic=3057.msg21792#msg21792

The basic idea is to use a class AB power amplifier to increase the gate drive current and reduce fall/rise times of the gate voltage. We decided to only leave the very bare minimum of components for this circuit to stay operational, and we came up with the following schematic : 

<img width="1829" height="761" alt="image" src="https://github.com/user-attachments/assets/790213b9-fcd5-4594-8faa-720daf19dece" />

And we have made sure to compare this circuit's performance to that of the standard resistive gate drive used in the unmodified circuit :
<img width="1657" height="723" alt="image" src="https://github.com/user-attachments/assets/c81a8b17-5465-446b-b0e6-d40483735f87" />

When U2's drain is high, D2 is off, and the 227.5 Ω pulls the base up to 19 V. Q1 turns on and charges U1's gate.
When U2's drain falls, D2 conducts and drags the base down through R7. Q1 turns off and Q3 turns on, discharging the gate.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/94eb9ab2-e6d8-4987-a663-b2092ce77b31" />

And because Q3 can never drag Vgs_U1 lower than [Vf(D2) + Vds(on)_U2 + Vbe(Q3) ] = [0.8 + Vds(on)_U2 + 0.7 ] = Vds(on) + 1.5V, as seen in the above illustration (voltage at the emitter of Q3) ( we decided to add D4 and C4 to shift the entire gate waveform down by 4.7V (once C4 is charged to 4.7V , D4 conducts and C4 starts acting like a constant voltage source).
This is needed due to the Q3 requiring at least 0.7V across its emitter and base to stay on and keep pulling charge out of U1's gate.
And this is why the supply voltage is 19V, to compensate for that shift, if it were 12V only, the gate voltage would not surpass 6.6V.

We start by comparing the Vgs waveforms in both designs : 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b6861f7a-bf51-4b0c-b9b0-3150cc9cb638" />
At the operating frequency of about 150kHz, the improved design beats the standard one in terms of rise times, this margin will only grow as the frequency increases, until reaching a point where the standard drive fails to hold the gate above Vthreshold for enough time.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/927307fa-0dd6-44fe-9e3c-f0ff54834ee8" />

Decreasing the pullup resistor value (227.5ohm) decreases the rise time (due to increased base drive current) but also increases that resistor's power dissipation . Using LTspice we iteratively changed R_pullup until we found that 227.5ohms only dissipated about 0.16W per resistor in the parallel combination , while allowing Vgs to rise to Vgs=10V within about 140ns (Rds(on) is rated at 10V)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5150e6d2-c272-4eac-9f48-0b6f76b00ca5" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fb29f133-2085-4105-b765-3c88fe56aa13" />

With the coupling set to zero , the primary coil oscillates at about 153kHz , call this Fp , the frequency of the primary oscillator.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cc26ff0e-3853-455b-94c9-128dabf9c5f8" />

The quarter wave resonance of the secondary coil is Fs = 153.4kHz (measured when unloaded)
By adding the secondary coil back (coupling about 0.244), we obtain a coupled oscillator, and the ZVS driver picks a pole to oscillate at .
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3e81a6ef-fba7-4f56-91a2-496dbfa3c1e3" />

In this simulation the oscillator chose the lower pole . The upper and lower poles (in the ideal lossless case where secondary side resistance = 0) can be found by the following formula : 

<img width="2007" height="391" alt="image" src="https://github.com/user-attachments/assets/44451b2c-fca7-4b03-a4c7-6dcbc83574ed" />


Changing the secondary side loading changes the frequency 
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/595813d4-f487-4948-8256-7be0f1938066" />

After changing the height of the primary coil and the primary side capacitance (C<sub>p</sub> = 235 nF), we compute the inductive parameters of the system using a MATLAB and C++ script : 

<img width="661" height="285" alt="image" src="https://github.com/user-attachments/assets/9f22a9d4-f38b-4715-9170-98247f71f004" />


Knowing that k = 0.304, C<sub>p</sub> = 235 nF and L<sub>p</sub> = 3.15 µH, we first compute the primary resonance:

<img width="2395" height="353" alt="eq_fp" src="https://github.com/user-attachments/assets/4a55f483-257f-4472-970f-c510d552b120" />

Then, knowing that F<sub>s</sub> = 153.4 kHz, we get:

<img width="1330" height="313" alt="eq_rho" src="https://github.com/user-attachments/assets/79f0311f-5dc8-4998-a175-7cb72376ff35" />

and the predicted upper and lower poles are:

| Pole  | Predicted | Measured  | Difference |
|-------|-----------|-----------|------------|
| Lower | 143.6 kHz | 142.6 kHz | +0.7 %     |
| Upper | 207.4 kHz | 206.7 kHz | +0.3 %     |

<img width="1080" height="1238" alt="gh" src="https://github.com/user-attachments/assets/e9c5aef5-e385-4645-9f8c-90689c38cca3" />
<img width="707" height="1280" alt="fg" src="https://github.com/user-attachments/assets/6dee0fa0-4f37-405b-a05a-1793869544fc" />

The driver initially started oscillating at the lower pole (powered only by 19V source), but as soon as the DC source was turned on , the driver jumped to the upper pole due to the arc loading the secondary coil. To get the best arc output, the operating frequency of the driver must be as close as possible to Fs.

////////////////////
Now that the simulation validated the proposed schematic , we move to the prototyping phase : 

We start by mounting the MOSFETs onto their corresponding heatsinks using thermal paste, and soldering the 1k pull down resistors across the gates and sources, along with the 18V bidirectional Zener clamp across the same two terminals.
<img width="2560" height="1920" alt="photo_24_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/a2c943ea-1653-4d18-8bf9-c290719d58c8" />

We then assemble the wooden casing of the driver, solder the chokes and the terminal blocks :
<img width="2560" height="1920" alt="photo_8_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/c936d689-6f83-413b-884c-e361956bb44c" />

Then we proceed by soldering twisted pairs to the gate source terminals, and to the cathodes of the feedback diodes (UF4007) , the pairs are necessary to reduce the stray inductance in the gate loops, that may cause ringing and overshoots in the gate voltages.(Notice that we did not add the 2.7ohm series gate resistors).
<img width="2560" height="1920" alt="photo_7_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/e811f844-86af-4b79-9564-7c581ccfe25c" />

Then we start assembling the gate drive circuit on a breadboard 
<img width="1920" height="2560" alt="photo_10_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/6aa3ad94-4357-4ad5-ab47-c09e170455a1" />

The circuit is tested by connecting an LC tank across the drains , with C = 1uF and L = 8uH for an oscillation frequency of about 55kHz,
The gate waveforms are shown below :

-Gate waveform with only the 19V adapter providing power 
<img width="2560" height="1436" alt="photo_5_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/06eda213-ea5d-412e-a191-2db05abea4bc" />

-Gate waveform with the DC source being turned on (filtered the output of the full bridge rectifier)
<img width="2560" height="1436" alt="photo_4_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/3d63f16b-0ddc-4fb7-8b58-a047e1c7db2e" />
The overshoots happen due to the unaccounted for stray inductances in the breadboard and wires.

Now that the circuit is working , we can finally solder the components on a perfboard and connect it to the inverter :
<img width="2560" height="1920" alt="photo_16_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/570dfffa-ba1b-4b02-9693-c0a0696c180c" />
<img width="2560" height="1920" alt="photo_20_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/1aaf7eea-d57a-43aa-b0d1-d3bfaee70f03" />
<img width="2560" height="1920" alt="photo_19_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/1cb9491c-c5d5-497c-bfa6-314a3872780d" />

Photos of the semi-finalized build are shown below :
<img width="2560" height="1920" alt="photo_21_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/c7c5eb40-868d-495d-9972-585daecde939" />
<img width="1920" height="2560" alt="photo_22_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/c5b2e543-733f-440e-a572-7d46e0df6e5d" />

We form a parallel resonant capacitor bank by soldering two 470nF 250V capacitors in series, then adding 4X 10nF 1600V capacitors in parallel with that series combination , yielding a total capacitance of 268.6nF .
<img width="1920" height="2560" alt="photo_13_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/9aebeb15-ac62-4ec0-b462-8b59b2dff867" />
<img width="960" height="1280" alt="photo_12_2026-12-29_20-48-54" src="https://github.com/user-attachments/assets/16c3e75a-17ca-4355-825d-e4be04d3ff56" />

And we now assemble the final system (yes in this revision , we were still using the breadboard):
<img width="1080" height="2400" alt="photo_2026-12-30_03-22-53" src="https://github.com/user-attachments/assets/3797dc5e-0273-46d3-9eb9-adcd0c1b2241" />
<img width="960" height="1280" alt="photo_2026-12-30_03-28-40" src="https://github.com/user-attachments/assets/96c63953-55c6-41c4-b4f3-7177d52fc318" />


Demonstrations : 

Wireless energy demo : https://youtu.be/qqPsEMmhQsM.

Tesla coil demo : https://youtube.com/shorts/eo-2LRAaB9U?feature=share.

Collaborators :
@yacine-abd11 : 
                 
                - Designed the layout for the gate drive circuit.

                - Assembled and soldered the perfboard prototype.
                
                - Helped in the recording of the gate waveforms for the breadboard prototype.
                

@idir456 :

           - Co-designed the improved gate drive circuit.

           - Derived a model to predict the upper and lower poles of the coupled system.
           
           - Helped in the troubleshooting of the prototype
           
           - Carried out measurement for the frequency of the oscillator with and without secondary loading.
           
           - Computed a proper value for the primary side resonant capacitor
           
           - Verified simulation results experimentally.
           

@banes1 : 

          - Assembled the breadboard prototype.
          
          - Helped in the troubleshooting of the breadboard version.
          
          - Recording the gate and LC tank voltage waveforms for the breadboard version.
          
          
@Anniii888 : - Recording the gate-source, drain, and LC tank voltage waveforms of the perfboard version.
          
@dexterab : 

            - Constructing the ZVS driver's wooden casing 
            
            - Assembling the final Tesla coil system.
            
            - Ensured the proper grounding of the system.
@massil : 
            -Soldering the capacitor bank

@saadouali-hash :

                  - Helped in the construction of the driver's wooden casing 
                  - Soldering the inductive chokes feeding the LC tank
                  
           
Special thanks to the Inelectronics Scientific Club (ISC) as a whole for providing us with the 220V to 48V step down transformer and the power drill.


Models used : 

* From POWBJT.LIB in github.com/kicad-spice-library/KiCad-Spice-Library
.MODEL BD175_6 NPN (IS=345F NF=1 BF=175 VAF=120 IKF=1 ISE=594P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=68.8M RB=.275 RC=27.5M XTB=1.5
+ CJE=98.6P VJE=.6 MJE=.3 CJC=64P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD175_10 NPN (IS=345F NF=1 BF=275 VAF=120 IKF=1 ISE=378P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=68.8M RB=.275 RC=27.5M XTB=1.5
+ CJE=98.6P VJE=.6 MJE=.3 CJC=64P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD175_16 NPN (IS=345F NF=1 BF=437 VAF=120 IKF=1 ISE=237P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=68.8M RB=.275 RC=27.5M XTB=1.5
+ CJE=98.6P VJE=.6 MJE=.3 CJC=64P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD176_6 PNP (IS=385F NF=1 BF=112 VAF=120 IKF=1 ISE=396P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=85.5M RB=.342 RC=34.2M XTB=1.5
+ CJE=220P VJE=.6 MJE=.3 CJC=143P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD176_10 PNP (IS=385F NF=1 BF=176 VAF=120 IKF=1 ISE=252P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=85.5M RB=.342 RC=34.2M XTB=1.5
+ CJE=220P VJE=.6 MJE=.3 CJC=143P VJC=.22 MJC=.2 TF=17N TR=240N)
.model UF4007 D(IS=3.28772u N=3.97671 RS=0.149734 IKF=0.15 EG=1.11 XTI=3 CJO=29.2655p VJ=0.851862 M=0.334552 FC=0.5 TT=184.973n BV=1000 IBV=0.2)
           - Derived a model to predict the upper and lower poles of the coupled system.
           
           - Helped in the troubleshooting of the prototype
           
           - Carried out measurements for the frequency of the oscillator with and without secondary loading.
           
           - Computed a proper value for the primary side resonant capacitor
           
           - Verified simulation results experimentally.
           

@banes1 : 

          - Assembled the breadboard prototype.
          
          - Helped in the troubleshooting of the breadboard version.
          
          - Recording the gate and LC tank voltage waveforms for the breadboard version.
          
          
@Anniii888 : - Recording the gate-source, drain, and LC tank voltage waveforms of the perfboard version.
          
@dexterab : 

            - Constructing the ZVS driver's wooden casing 
            
            - Assembling the final Tesla coil system.
            
            - Ensured the proper grounding of the system.
@massil : 
            -Soldering the capacitor bank

@saadouali-hash :

                  - Helped in the construction of the driver's wooden casing 
                  - Soldering the inductive chokes feeding the LC tank
                  
           
Special thanks to the Inelectronics Scientific Club (ISC) as a whole for providing us with the 220V to 48V step down transformer and the power drill.


Models used : 

* From POWBJT.LIB in github.com/kicad-spice-library/KiCad-Spice-Library
.MODEL BD175_6 NPN (IS=345F NF=1 BF=175 VAF=120 IKF=1 ISE=594P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=68.8M RB=.275 RC=27.5M XTB=1.5
+ CJE=98.6P VJE=.6 MJE=.3 CJC=64P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD175_10 NPN (IS=345F NF=1 BF=275 VAF=120 IKF=1 ISE=378P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=68.8M RB=.275 RC=27.5M XTB=1.5
+ CJE=98.6P VJE=.6 MJE=.3 CJC=64P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD175_16 NPN (IS=345F NF=1 BF=437 VAF=120 IKF=1 ISE=237P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=68.8M RB=.275 RC=27.5M XTB=1.5
+ CJE=98.6P VJE=.6 MJE=.3 CJC=64P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD176_6 PNP (IS=385F NF=1 BF=112 VAF=120 IKF=1 ISE=396P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=85.5M RB=.342 RC=34.2M XTB=1.5
+ CJE=220P VJE=.6 MJE=.3 CJC=143P VJC=.22 MJC=.2 TF=17N TR=240N)
.MODEL BD176_10 PNP (IS=385F NF=1 BF=176 VAF=120 IKF=1 ISE=252P NE=2
+ BR=4 NR=1 VAR=20 IKR=1.5 RE=85.5M RB=.342 RC=34.2M XTB=1.5
+ CJE=220P VJE=.6 MJE=.3 CJC=143P VJC=.22 MJC=.2 TF=17N TR=240N)
.model UF4007 D(IS=3.28772u N=3.97671 RS=0.149734 IKF=0.15 EG=1.11 XTI=3 CJO=29.2655p VJ=0.851862 M=0.334552 FC=0.5 TT=184.973n BV=1000 IBV=0.2)
