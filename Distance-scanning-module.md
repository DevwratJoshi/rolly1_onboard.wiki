#### Distance scanning module structure  
TODO: Construction and stats about the distance scanning module

#### Servo working
##### Servo details
The servo used in the SG90. It expects a 20ms PWM pulse.   
The servo values are set with a duty cycle of between 1ms and 2ms.  
1ms = 5% of the total duty cycle  
2ms = 10% of the duty cycle  

##### Program working
The program allows the user to set the scan resolution in radians/distance. 
This value is R (radians the servo turns between each distance measurement)  
Therefore, each subsequent call to ChangeDutyCycle is sent the value:  
lastdutycycle + (R/PI)\*(10 - 5)     -> For counter-clockwise movement and  
lastdutycycle - (R/PI)\*(10-5)       -> For clockwise movement   

GPIO PWM module allows the duty cycle to be written as a percentage of the total pulse width. 
 