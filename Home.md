Welcome to the LED-Matrix wiki!

_**Introduction:**_

This wiki page is here to describe the peripheral I chose for my midterm chip selection: the LED Matrix.

This page will describe the peripheral, explain the code of functions written for it, and showcase a demo of the functions.


_**Peripheral Description**_

The LED Matrix that is used for this code was the Sainsmart LEDuino 8x32 LED Matrix. The IC LEDs that are used in this matrix are the WorldSemi WS2812B LEDs. These LEDs are individually controlled 24bit RGB LEDs. These LEDs are controlled by sending arrays of 24bit data through each LED in a cascading series. These LED bit data are sorted in order of Green, Red, and Blue, with the highest bit of data (7) coded first, then the next down to bit 0. More information can be found in the datasheet and website for the product.

Datasheet: https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf

Website: https://www.sainsmart.com/products/sainsmart-leduino-diy-led-matrix-rgb-flexible-addressable-led-panel#idTab1


**_Code Description_**

Due to many difficulties in operating libraries, files, and writing code in C for the AVR-GCC, I was not able to produce any deliverables within C code that is compliable and executable with AVR-GCC. To not have nothing to show, I have Arduino IDE code that houses multiple functions to assist users in operating the LED matrix. For reference, the main library I was using to try and write C code for AVR-GCC is below.

C-Code GitHub Repository: https://github.com/cpldcpu/light_ws2812

In Arduino IDE, there is a library called FAST_LED that came with the LED Matrix documentation. Using this library, I created different functions that perform basic tasks that are commonly used. These functions include:

Turning all of the LEDs on

Turn all LEDs off

Turn a select few LEDs on
 
Change the color of all current LEDs that are on

Send a dot from the first LED to last in order

These simple functions are used constantly when interfacing with the LED Matrix, so having these functions as one line codes to be used when running a program is invaluable. Functions such as turning all of the LEDs off, and turning on select LEDs of the matrix are extremely important for interfacing with the LED matrix to be used in projects. Below is a demo of the code working. The blank file with the functions is labeled "LED_Matrix_Functions" and the demo code is labeled "Matrix_Functions_Demo".

The functions of the code will almost always ask for the color combination of the colors that want to be displayed. This combination is in the order of G,R,B. Other functions may want other inputs such as an array of what LEDs to turn on, and the size of the array. These are explained in the comments of the code.

GitHub Repository of FAST_LED Library: https://github.com/FastLED/FastLED

**_Demo_**

The YouTube video below is a demonstration of all of the functions of the code. It starts with turning all of the LEDs on, then off. It then turns on a select number of LEDs determined by an array, changes the color of those LEDs, then runs a dot from the first LED in series to the last in order.

Youtube Link: https://youtube.com/shorts/z8RnM0ad74Y?feature=share