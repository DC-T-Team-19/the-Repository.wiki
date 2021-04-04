Welcome to the the-Repository wiki!
# Programming Guide
## Files
### When adding our files ensure to put them in the 
* "Core/Src" for the '.c' files
* "Core/Inc" for the '.h' files

### These header files then need to be added to the top of the 'main.c' file:

1. /* Includes */
1. #include "main.h"
1. /* Private includes */
1. /* USER CODE BEGIN Includes */
1. #include "basicFunctions.h"
1. #include "interfacing.h"
1. /* USER CODE END Includes */

## Pins
* PA2 - Joystick X
* PA3 - Joystick Y
* PC1 - Pot 1
* PC2 - Pot 2
* PC4 - Pot 3
* PC5 - Pot 4
* PB12 - Button 1
* PB13 - Button 2
* PB14 - Button 3
* PB15 - Button 4

# Functions

## void initialiseAudio(void)
- Sets up the audio by initialising the DAC

## void setupAudio(void)
- Creates the sine table

## void mainWhileLoop(void)
- Checks if the first or second half of the buffer is full and fills the required buffer.


