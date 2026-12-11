# Audio-Player
I have designed an audio player using ESP32 and TLV320AIC3104 which will basically play an audio stored in a SDcard. 

ESP32 is interfaced with TLV320AIC3104 by I2C and I2S, now I2C is used for register configuration and I2S is used for audio data
...

Well even the design is very simple and straight forward but there are some complications while setting up ESP with the CODEC via I2C, 
I've configured the CODEC's output registers for a capless differential output which I could directly feed it to 3.5mm jack but if your heaphone is having higher impedance than 16ohms then you must use the TI's recommended design to drive them.

Making sure the audio buffer size and resolution of the data which we are reading in ESP32 is very important cause I have written the firmware which could efficiently play the audio files with 44.1Khz sampling rate and it indeed provides high quality clean output.

but why do i need this?
again, cause it provides high power and clean output if the board placement and routing is properly done, I have separated the digital and analog ground in the PCB and also isolated the digital and analog components symmetrically from eachother.
being honest i need this cause i dont have a 3.5mm jack on my phone... :( 

Note: if you are using differential output or single ended output then I recommend using a buffer incase of any other CODEC or DAC is used. However, TLV320AIC3104 gives the configuration of capless output but thats not the case if you use any other DAC...
Also 1.8inch TFT LCD display is used and its already a banger if you are using black and green contrast which gives you retro feel all over. The display is connected with ESP32 for data...
I've added the schematic but I have not added any buttons or rotary encoders in it.

I have also added BQ24074 for charging the battery using type-C along with 2 LDOs, TLV7103318. One LDO is powering all the digital components and part of the board meanwhile the other one is powering only analog components and it is done to avoid any noise interference while audio is played.
You can minimize the design as much as you want which gives a great handy and retro device for a walks or chilling or whatever you know. 
