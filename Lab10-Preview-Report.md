# Lab10 Preview Report
###Topics

* Motor controls with microcontrollers
* Compass sensors


### Motor controls with microcontrollers
* **Introduction**


A motor controller is an electronic device (usually comes in the shape of a bare circuit board without enclosure) that acts as an intermediate device between a microcontroller, a power supply or batteries, and the motors.

Although the microcontroller (the robot’s brain) decides the speed and direction of the motors, it cannot drive them directly because of its very limited power (current and voltage) output. The motor controller, on the other hand, can provide the current at the required voltage but cannot decide how fast the motor should turn.

Thus, the microcontroller and the motor controller have to work together in order to make the motors move appropriately. Usually, the microcontroller can instruct the motor controller on how to power the motors via a standard and simple communication method such as UART (a.k.a. serial) or PWM. Also, some motor controllers can be manually controlled by an analogue voltage (usually created with a potentiometer).


* **Related parts of our lab**

In this lab, we will use the microcontroller on Boe-Bot to control the continuous servo motor.


* **Questions about the topic or our lab**


No.


###Compass sensors
* **Introduction**  

A compass is an instrument used for navigation and orientation that shows direction relative to the geographic "cardinal directions", or "points". 


Small compasses found in clocks, mobile phones, and other electronic devices are solid-state compasses, usually built out of two or three magnetic field sensors that provide data for a microprocessor. The correct heading relative to the compass is calculated using trigonometry.


Often, the device is a discrete component which outputs either a digital or analog signal proportional to its orientation. This signal is interpreted by a controller or microprocessor and used either internally, or sent to a display unit. The sensor uses highly calibrated internal electronics to measure the response of the device to the Earth's magnetic field.


* **Related parts of our lab**  

In this lab, we will use HMC5883L as our digital compass.


* **Questions about the topic or our lab**

如果是一步一步照著實驗流程走應該是不會有問題。


比較好奇的是不知道多久以後才有能力針對不同硬體編寫kernel（大學好像沒有這方面的課程？）