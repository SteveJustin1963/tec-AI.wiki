## TensorFlow Lite on an AVR ATtiny85 microcontroller:
steps
- Install the Arduino Integrated Development Environment (IDE): This is the development environment that you'll use to write, compile, and upload your TensorFlow Lite code to the ATtiny85.
- Install the TensorFlow Lite for Microcontrollers library: This library provides a low-level API for running TensorFlow Lite models on microcontrollers, including the ATtiny85. You can install the library through the Arduino Library Manager.
- Convert your TensorFlow model to a TensorFlow Lite model: TensorFlow Lite uses a smaller and more efficient format for running machine learning models on low-power devices. You can convert your TensorFlow model to TensorFlow Lite using the TensorFlow Lite Converter.
- Write code to run your TensorFlow Lite model: You'll need to write code in C++ to interact with the TensorFlow Lite for Microcontrollers library and run your machine learning model on the ATtiny85. The code should include the following steps:
  - a. Load the TensorFlow Lite model into memory
  - b. Prepare the input tensors
  - c. Invoke the TensorFlow Lite interpreter to perform the inference 
  - d. Process the output tensors
 - Compile and upload your code: Use the Arduino IDE to compile your code and upload it to the ATtiny85.
 - Test and debug your code: Use the Arduino IDE's serial monitor or other debugging tools to test and debug your code.

Note that these are just general steps and may vary depending on the specifics of your TensorFlow Lite project. You'll need to refer to the TensorFlow Lite for Microcontrollers documentation and the Arduino IDE documentation for more detailed information on how to use TensorFlow Lite on the ATtiny85.



## Ref
- https://en.wikipedia.org/wiki/Pulse-coupled_networks
- https://github.com/ForthWin/Mind-forth-AI-main
- http://mind.sourceforge.net/forth.html
- http://mind.sourceforge.net/m4thuser.html
- https://hackaday.com/tag/tty/, https://www.youtube.com/watch?v=OYJti8dJMV4
- https://en.wikipedia.org/wiki/MegaHAL
- https://en.wikipedia.org/wiki/Hidden_Markov_model
- https://www.tensorflow.org/lite/microcontrollers#:~:text=TensorFlow%20Lite%20for%20Microcontrollers%20is,can%20run%20many%20basic%20models.



