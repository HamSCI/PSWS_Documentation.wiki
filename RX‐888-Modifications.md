# Why do we need to modify the RX-888?

Even though the RX-888 is a high-performance software-defined radio, it has a couple of frailties that hinder it. 

It's first is that for our needs, we need a sampling clock with an accuracy of 10 mHz, which is higher what the RX-888 internal oscillator provides. Fortunately, the device includes a small connector on it's circuit board that can be connected to an external reference clock which fits our needs. Unfortunately, this connection is tied to the input of the Rx-888's clock generator chip and therefore is a very high impedance port, and there are clamp diodes on this connection that can cause asymmetrical clipping if the input clock isn't AC-coupled. The clamps and unterminated cable can cause distortion and ringing on the clock signal, which will disturb the RX-888 clock generator's operation. Paul Elliott, WB6CXC, designed the Turn Island Systems RX-888 Clock Kit to address this. The kit includes an interface board which provides the appropriate termination, attenuation, and isolation for an external reference clock, such as a Bodnar or similar GPSDO, a replacement back panel, and a 10 cm jumper cable. Do note that after this modification is complete, the RX-888 won't operate without the external clock, but this modification can be easily reversed.

Second is that the RX-888 has poor thermal control, and can get very hot. To address this, you can reduce the sampling rate, or you can add a large thermal pad to the bottom of the board. We recommend the second, as it makes good contact to the chassis and heat sink, and the RX-888 Clock Adapter Kit contains the supplies to address this. It includes a thermal pad assembly, which includes a thermal pad with cooper foil tape attached 

RX888 Clock Kit and Thermal Pad

The manual is available online [RX888 Clock Kit Manual](https://turnislandsystems.com/wp-content/uploads/2024/05/RX888-Kit-2.pdf).
