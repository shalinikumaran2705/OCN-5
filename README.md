# Free-Space Optical Communication (FSO) Implementation

## Aim: 
To implement and analyze a free space optical communication link using a laser/LED transmitter and photodiode/APD receiver.

## Apparatus/Software Required:
Python Colab

## Theory:
	FSO uses light beams to transmit data through free space instead of fiber.
	Performance depends on distance, alignment, and atmospheric attenuation.
	Received power decreases exponentially with distance.

## Formula:
Loss=10⋅〖log⁡〗_10 (P_in/P_out )

## 1
## Setup the Transmitter
Info
Prepare the optical source for transmission.
	Use a Laser/LED source
	Mount it on an optical bench
	Ensure stable power supply

## 2
## Align the Optical Path
Warning
Proper alignment ensures maximum received signal.
	Place transmitter and receiver in line of sight
	Adjust using lenses/mirrors if needed
	Minimize beam divergence

## 3
## Connect the Receiver
Setup the photodiode/APD to detect the optical signal.
	Mount detector opposite to transmitter
	Connect to oscilloscope for signal observation
	Record received power

## 4
## Measure Received Power
Collect data at different distances.
Loss = 10 log10(Pin / Pout)
	Vary distance (1 m, 5 m, 10 m, etc.)
	Note received power in µW
	Calculate link loss

## 5
## Plot Graphs
Visualize performance of FSO link.
	Plot Received Power vs Distance
	Observe exponential decay trend
	Compare with theoretical model

## 6
## Conclude Results
Success
Summarize findings of the experiment.
	Reliable communication up to ~10 m indoors
	Loss increases with distance
	Alignment critical for performance

## Sample Output
Graph: Received Power vs Distance (decay curve)
<img width="630" height="467" alt="image" src="https://github.com/user-attachments/assets/0ec8bb24-ddfb-4d3a-b0f2-a5b661798ad4" />
<img width="672" height="466" alt="image" src="https://github.com/user-attachments/assets/2a113e54-2433-4072-ba62-16539939e93a" />
<img width="672" height="461" alt="image" src="https://github.com/user-attachments/assets/448e0d3f-a834-4e14-953f-4d429b7a9996" />

## Python Code
```py
import numpy as np
import matplotlib.pyplot as plt

L, lambda0 = 2, 550
V = np.linspace(0.1, 20, 100)
R = np.linspace(0, 50, 100)

def q(v):
    return 1.6 if v > 50 else 1.3 if v > 6 else 0.585*v**(1/3)+0.34

tau = 4.343*(3.91/V)*(1550/lambda0)**(-np.array([q(v) for v in V]))*L
rain = 1.076*R**0.67

lam = np.linspace(800, 1600, 100)
tau_lam = [4.343*(3.91/2)*(x/lambda0)**(-q(2))*L for x in lam]

plt.figure()
plt.plot(V, tau)
plt.xlabel("Visibility (km)")
plt.ylabel("Atmospheric Attenuation (dB)")
plt.title("FSO Attenuation vs Visibility (Kruze Model)")
plt.grid()
plt.show()

plt.figure()
plt.plot(R, rain)
plt.xlabel("Rain Rate (mm/hr)")
plt.ylabel("Rain Attenuation (dB/km)")
plt.title("Rain Attenuation in FSO Link")
plt.grid()
plt.show()

plt.figure()
plt.plot(lam, tau_lam)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Attenuation (dB)")
plt.title("Attenuation vs Wavelength (Fog Condition)")
plt.grid()
plt.show()
```
## Output
<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/01aad6fc-dd37-4ae0-b3b4-71da6a2a82c0" />

<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/ac4cbea4-1d0a-47b5-83c8-d278708902c2" />

<img width="563" height="455" alt="image" src="https://github.com/user-attachments/assets/aba537b8-305a-4766-a087-e5c504e78aaf" />

## Result

Reliable FSO link up to ~10 m indoors; beyond that, signal quality degrades significantly.
