
 # Verification:

Encoding:
The internal function of the program depends mostly on the encode and decode capabilities. In terms of testing, we used a variety of different input files and formats to ensure that the program wouldn't just break when it encountered a format that it's not familiar with. We ran into some problems, with certain input formats but we simply solved this issue by forcing every input into an ARGB format before encoding which helped with consistency and accuracy. In respect to other aspects of the program, we also did extensive testing to see what would happen when a user tries to encode a message over a photo that already has a message encoded within it. Our tests proved that the program simply overwrites that data because the LSB is reset before encoding a new message. Lastly, we tested for encoding large amounts of text to ensure it wouldn't break and we determined that most standard photos could handle a fairly large amount of text which makes it practical for most use cases.

Decoding:
As far as the decoding capability, we ran multiple tests to ensure that the string of text returned was accurate and not missing any parts. Additionally, we tested decode on photos that had no encoded message to see what would happen and we designed that the program will simply state "no hidden message found in the file" to alert the user



# Validation:
,while validation is the idea of whether the product actually meets the customer’s needs (“Did we build the right product?").
