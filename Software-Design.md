
<img width="3709" height="500" alt="VisualCrypto" src="https://github.com/user-attachments/assets/fbffb31a-221d-40ab-ba19-6d013eda1549" />



Our program is a Java based program that is designed to perform Image Steganography. The program is built around four main classes including Main, Encode, Decode, and BitChange which are each explained in detail below:


Main - The Main class is essentially where the program starts. The role of the Main class is very simple and it's where the user is able to choose either the encode or decode function. It doesn't perform any direct processing, it simply calls the appropriate methods in either the Encode or Decode class based on user input.

Encode - The Encode class is responsible for handling the process of encoding on the user side. This involves the user proving a desired image and a text message. The class ensures that the file exists and then collects the message input. Both the image and message are passed to BitChange class, where the actual bit-level modifications will take place.

Decode - Similar the Encode class, the Decode class is responsible for handling the user side of the decode process. The Decode class takes a provided image from the user and verifies it. Once validated, the image is passed to the BitChange class where the hidden message is extracted and returned to the user.


BitChange - The BitChange class is where all the actual changes are made. This particular class is responsible for modifying and reading the LSB or least significant bit of the RGB values within an image. During the encoding process, it converts the message into binary and embeds each bit into the image pixels. On the other hand, during the decoding process it reads the LSB's from the image pixels and essentially reconstructs the original message from the extracted binary data. This class contains the main logic of the program and is used by both the encode and decode classes.


<!--
It is not enough to just have a diagram; the diagram must be explained. So, this page must also include a description of the class-level design of your system: what are the major classes and what are their objects' responsibilities, are they singleton classes, etc. Your document should also discuss control issues, e.g.: Are you using threading? Is there external communication that affects control? Think of it this way: if you were just hiring on to the project starting at this iteration, what would YOU want to be able to read about the system so that you can understand it and start contributing? The good design document will be exactly that (and will get graded highly!).  -->