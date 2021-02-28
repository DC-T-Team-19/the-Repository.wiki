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


# Functions

## void initialiseAudio(void)
- Setups up the audio by initialising the DAC

## void setupAudio(void)
- Creates the sine table



