# EXPT-1-GENERATION-AND-DETECTION-OF-AM-USING-SCILAB
Generation and detection of Amplitude Modulation (AM) using SCILAB. This experiment demonstrates the generation of AM signals by varying the carrier amplitude according to the message signal and the recovery of the original message signal using envelope detection. Includes simulation and waveform analysis.
# AIM: 
To generate and detect the amplitude modulation and demodulation using 
SCILAB and to calculate modulation index of AM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Modulation can be defined as the process by which the characteristics of carrier 
wave are varied in accordance with the modulating wave (signal). Modulation is 
performed in a transmitter by a circuit called a modulator. 
Need for modulation is as follows: 
 Avoid mixing of signals 
 Reduction in antenna height 
 long distance communication 
 Multiplexing 
 Improve the quality of reception 
 Ease of radiation. 
Amplitude Modulation is the process of changing the amplitude of a relatively high 
frequency carrier signal in proportion with the instantaneous value of the modulating 
signal. The output waveform contains all the frequencies that make up the AM signal and 
is used to transport the information through the system. Therefore the shape of the 
modulated wave is called the AM envelope. With no modulating signal the output 
waveform is simply the carrier signal. Coefficient of modulation is a term used to 
describe the amount of amplitude change present in an AM waveform. There are three 
degrees of modulation available based on value of modulation index. 
1) Under modulation : m<1, Em < Ec 
2) Critical modulation: m-1, Em = Ec 
3) Over modulation: m>1, Em > Ec 
Note: Keep all the switch faults in off position
# Code
<img width="1431" height="1600" alt="WhatsApp Image 2026-12-29 at 8 23 05 AM" src="https://github.com/user-attachments/assets/b7a15b91-7110-45a1-a0ed-b6f420b85b69" />
<img width="1524" height="1043" alt="WhatsApp Image 2026-12-29 at 8 23 04 AM" src="https://github.com/user-attachments/assets/1ee6c384-112e-4b7a-9da9-7c785d0bc892" />

# Algorithm  
1. Define Parameters 
First, define the parameters for your signals: 
 Carrier frequency (fc) 
 Modulating signal frequency (fm) 
 Sampling frequency (Fs) 
 Duration of the signal (T) 
2.Create a time vector based on the sampling frequency and duration. 
3. Create Modulating Signal 
Define the modulating signal (message signal). 
4. Create Carrier Signal 
Define the carrier signal. 
5. Perform Amplitude Modulation 
Multiply the carrier signal by the modulating signal plus 1 (to ensure the modulation 
depth). 
6. Plot the Signals 
Visualize the modulating, carrier, and modulated signals. 
7. Demodulate the AM Signal 
To demodulate, you can use envelope detection. One way is to rectify the signal and then 
apply a low-pass filter.  
8. Plot the Demodulated Signal 
Visualize the demodulated signal. 
9. Compare Signals 
Compare the original modulating signal with the demodulated signal. 
PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
# TABULATION
<img width="1599" height="641" alt="WhatsApp Image 2026-12-29 at 8 23 04 AM (1)" src="https://github.com/user-attachments/assets/9ae6dad2-6e63-47fe-8741-8d31de254df5" />


# CALCULATION
<img width="1018" height="1600" alt="WhatsApp Image 2026-12-29 at 8 23 04 AM (2)" src="https://github.com/user-attachments/assets/fc1b554e-d7e0-44f6-ae6a-7455832c31ed" />
<img width="1600" height="1013" alt="WhatsApp Image 2026-12-29 at 8 23 03 AM" src="https://github.com/user-attachments/assets/3154da17-8c54-4384-a4d8-f6f43ddc0323" />

# MODEL GRAPH 
<img width="1600" height="899" alt="WhatsApp Image 2026-12-29 at 8 23 03 AM (1)" src="https://github.com/user-attachments/assets/71dbc9aa-16d0-4f34-bc4d-af4319bca3a8" />
# Mark split up
<img width="1600" height="753" alt="WhatsApp Image 2026-12-29 at 8 23 03 AM (2)" src="https://github.com/user-attachments/assets/b2afff07-e53f-4a4a-86dc-15fba3db5fb2" />



# RESULT
<img width="1600" height="677" alt="WhatsApp Image 2026-12-29 at 8 23 03 AM (3)" src="https://github.com/user-attachments/assets/ea8539c7-0a32-4e41-b2ca-6968f87dc1fe" />




