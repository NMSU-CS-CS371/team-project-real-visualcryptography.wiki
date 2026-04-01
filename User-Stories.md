### #1 - Image Selection:

Story:
 As a user, I would like to have the ability to select any image from any directory so that I can use a desired photo.

Elaboration:
A user must be able to select any desired image which requires that the program lets users select images located anywhere within their directories.



Constraints: 
None 


Effort Estimation: 
3


Acceptance Test:



### #2 - Image File Extensions

Story:
 As a user, I want to be able to use multiple file types so I can use any image.

Elaboration:
 A user must be able to use the most common file types (png and jpeg)

Constraints: 
Every image is converted to a png.


Effort Estimation:
8


Acceptance Test:





### #3 - Locally Run

Story: As a user, I would like the program to run locally, so that my information is less susceptible to hacking.

Elaboration: Users must have confidence that their information is safe which is best achieved by running the program locally. Running the program locally avoids transmitting unnecessary information over the internet.

Constraints: 
None

Effort Estimation: 
1

Acceptance Test:


### #4 - Image Size and Quality

Story:
 As a user I want to be able to upload any image and get an image of the same size and quality.

Elaboration:
 If a user adds an image that image must be the same dimensions and have the same quality as before (not blurry or sharp).

Constraints:
 None

Effort Estimation: 
3

Acceptance Test:



### #5 - Encode

Story: As a user, I would like the program to properly encode the image so that I can use it at a later time to retrieve information.

Elaboration: The program must allow users to encode their images which can then be used at a later time to retrieve information.

Constraints: bufferedImage and ImageIo have issues with JPEG files.

Effort Estimation: 55

Acceptance Test:



### #6 - Decode

Story: As a user, I would like the program to properly decode an image so that I can retrieve accurate information.

Elaboration: Users must have confidence that the information embedded in the image is accurate.

Constraints: None

Effort Estimation: 21

Acceptance Test:


