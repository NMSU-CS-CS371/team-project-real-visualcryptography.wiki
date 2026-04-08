
<img width="3709" height="500" alt="VisualCrypto" src="https://github.com/user-attachments/assets/fbffb31a-221d-40ab-ba19-6d013eda1549" />



Our program is a Java based program that is designed to perform Image Steganography. The program is built around four main classes including Main, Encode, Decode, and BitChange.


Main - The Main class is essentially where the program starts. The role of the Main class is very simple and it's where the user is able to choose either the encode or decode function. It doesn't perform any changes, it simply calls the appropriate methods.

Encode - The Encode class is responsible for handling the process of encoding on the user side. This involves the user proving a desired image and text. The class ensures that the file exists and then asks the user for the text upon which both are passed to BitChange class, where the actual bit modifications will take place.

Decode - Similar the Encode class, the Decode class is responsible for handling the user side of the decode process. The Decode class is designed to take an image and then direct that image to the BitChange class where the actual decoding process will take place.



BitChange - The BitChange class is where all the actual changes are made. This particular class calls the


<!--
It is not enough to just have a diagram; the diagram must be explained. So, this page must also include a description of the class-level design of your system: what are the major classes and what are their objects' responsibilities, are they singleton classes, etc. Your document should also discuss control issues, e.g.: Are you using threading? Is there external communication that affects control? Think of it this way: if you were just hiring on to the project starting at this iteration, what would YOU want to be able to read about the system so that you can understand it and start contributing? The good design document will be exactly that (and will get graded highly!).  -->