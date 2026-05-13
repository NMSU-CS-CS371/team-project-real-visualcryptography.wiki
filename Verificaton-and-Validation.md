
 # Verification:

Encoding:
The internal function of the program depends mostly on the encode and decode capabilities. In terms of testing, we used a variety of different input files and formats to ensure that the program wouldn't just break upon encountering a format that it didn't like. We ran into some problems, with certain input formats but we simply solved this issue by forcing every input into an ARGB format before encoding which helped with consistency and accuracy. In respect to other aspects of the program, we also did extensive testing to see what would happen when a user tries to encode a message over a photo that already has a message encoded within it. Our tests proved that the program simply overwrites that data because the LSB is reset before encoding a new message. Lastly, we tested for encoding large amounts of text to ensure it wouldn't break and we determined that most standard photos could handle a fairly large amount of text which makes it practical for most use cases.

Decoding:
As far as the decoding capability, we ran multiple tests to ensure that the string of text returned was accurate and not missing any parts. Additionally, we tested decode on photos that had no encoded message to see what would happen and we determined that the program will simply state "no hidden message found in the file" to alert the user and notify them to try another photo. The tests proved that the decode capability works properly and reacts appropriately when it encounters different inputs.



# Validation:

The goal of the overall program was to create a practical and user-friendly steganography tool where users can securely hide and retrieve text within image files. For validation, the key is to examine the program from the side of the user to ensure it meets the needs and frankly wants of potential users.

Encoding and decoding:
The encoding and decoding processes were designed with simplicity in mind. All the user is expected to do, is select an image, input a message, and then select encode. On the other side, the decoding process is similar, and all the user needs to do is provide the encoded image back and the program handles the rest of the work. The user is not expected to understand any of the underlying LSB or ARGB processes, but instead it's designed with a GUI to be intuitive and simple for users of all kinds.

Additionally, we designed the program to ensure that photos remain virtually unchanged to the human eye. Although we are modifying the LSB the image looks unchanged which is important because users should have confidence that their encoded images won't look suspicious for potential bad actors to exploit. This validation mainly ensures that the program achieves its purpose of hiding information discreetly without altering the usability or appearance of the image.


In addition, we evaluated the practicality of the system by testing it with real-world use cases. No user wants a program that isn't reliable or consistent, with that in mind we tested the ensure that the program was able to successfully encode and decode messages across different image types and sizes, demonstrating that it can be reliably used in typical scenarios. The ability to handle reasonably large messages further supports its usefulness for everyday applications.


Finally, we confirmed that the system provides meaningful feedback to the user. For example, when attempting to decode an image without a hidden message, the program clearly informs the user rather than producing incorrect or confusing output. This improves usability and ensures that users can trust the results produced by the program. Because it's designed for all users, we built in safeguards to ensure a user understands what the program wants and when it needs additional information which is always helpful.

Overall, the validation process shows that the system not only functions correctly but also fulfills its intended purpose as a reliable, useable, and simple steganography tool. Our validation proves that the tool has countless use cases and is appealing to a wide audience especially those who prioritize security.
