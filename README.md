# TFT Screen
I made a basic TFT screen for half life. It uses a basic 2.8" 240×320 SPI TFT with touch and a Rasberry Pi Pico. It also has 6 Cherry MX keys and one bourns slider pot.
## In depth description of components.
I am using kicad software and am using the 2.8" 240×320 SPI TFT with touch for the screen, which consists of the
* ILI9341 screen chip
* XPT2046 touch chip
I am also using
* A rasberry pi pico 2
* 6 Cherry MX
* 1 Bourns Slider pot
I also used 2 capacitors and 2 transistors
## Project showcase
<img width="873" height="671" alt="Screenshot 2026-11-01 215204" src="https://github.com/user-attachments/assets/5fe384eb-bf7c-4def-b0cb-6b3df004e05a" />
<img width="1557" height="817" alt="Screenshot 2026-11-01 220945" src="https://github.com/user-attachments/assets/919dffcc-abdf-413d-8dff-02feac3f0a37" />
These are the images of the projects pcb  and  schematic respectively.

Using JLCPCB for the PCB and aliexpress for the other components.
## Use 
I also vibe coded some basic code for the tft screen because I didnt really know c++. It currently receives input from the matrix, but I'll add code for the screen later on, focusing on input for now.

I plan on adding games/photos/videos that I can display on the screen, or maybe like text based games.
