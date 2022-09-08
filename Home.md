# Welcome to the ELi_MdM_4_00 wiki!

Provides documentation for ELi_MdM_4_00 which is a ELagori motor driver capable of driving 3.6 A current at a voltage of 6.5 - 45V

## Structures
### Name: MD3_6_4_00_Pinconfig
### Members: 
01. IN1 - type: uint8_t - Jumper corresponding to Channel 1
02. IN2 - type: uint8_t - Jumper corresponding to Channel 2

## Class definitions
### Name: MD3_6_4_00_SD
The class defines the variables and methods for driving a single directional motor. 
### Members:
01. **MD3_6_4_00_SD(MD3_6_4_00_Pinconfig p, float maxspeed = 100, float maxrate = 1, mcpwm_unit_t unt = MCPWM_UNIT_0, mcpwm_io_signals_t io = MCPWM0A, uint32_t f = 100)**
The function is a constructor for the class MD3_6_4_00_SD. It sets up the timer and motor control hardware of the ESP32 processor. 
Inputs:
> * **p** - type: MD3_6_4_00_Pinconfig -  Contains the jumper number used for the Motor. Only IN1 is considered. IN2 is ignored. 
> * **maxspeed** - type: float - Maximum speed of the motor i.e speed of the motor when duty cycle is 1. If the maximum value is unknown give it as 100.
> * **maxrate** - type: float - Time taken to go from 0 - maxspeed.  
> * **unt** - type: mcpwm_unit_t - ESP32 has 2 Motor control units, This variable chooses which unit has to be chosen, available options are MCPWM_UNIT_0 and MCPWM_UNIT_1
> * **io** - type: mcpwm_io_signal_t - The timer and channel to be used for driving the motor. Available options are MCPWM0A, MCPWM0B, MCPWM1A, MCPWM1B, MCPWM2A, MCPWM2B
> * **f** - type: uint32_t - PWM frequency, default is 100 Hz and the maximum is 1000 Hz.

02. **void startmotor()**
The function is used to start the motor. 

03. **void setspeed_lin(float speed)**
The function sets the speed of the motor. 
> * **speed** - type: float - Speed of the motor to be set, Basically sets the duty cycle. -ve and +ve values rotates motor in opposite directions. 

04. **void stopmotor()**
The function is used to stop the motor. 

***

### Name: MD3_6_4_00_DD
The class defines the variables and methods for driving a dual directional motor.
### Members:
01. MD3_6_4_00_DD(MD3_6_4_00_Pinconfig p, float maxspeed = 100, mcpwm_unit_t unt = MCPWM_UNIT_0, mcpwm_timer_t t = MCPWM_TIMER_0, uint32_t f = 100)
The function is a constructor for the class MD3_6_4_00_DD. It sets up the timer and motor control hardware of the ESP32 processor. 
Inputs:
> * **p** - type: MD3_6_4_00_Pinconfig -  Contains the jumper number used for the Motor. Both IN1 and IN2 are considered
> * **maxspeed** - type: float - Maximum speed of the motor i.e speed of the motor when duty cycle is 1. If the maximum value is unknown give it as 100. 
> * **maxrate** - type: float - Time taken to go from 0 - maxspeed.  
> * **unt** - type: mcpwm_unit_t - ESP32 has 2 Motor control units, This variable chooses which unit has to be chosen, available options are MCPWM_UNIT_0 and MCPWM_UNIT_1
> * **t** - type: mcpwm_timer_t - The timer be used for driving the motor. Available options are MCPWM_TIMER_0, MCPWM_TIMER_1, MCPWM_TIMER_2.
> * **f** - type: uint32_t - PWM frequency, default is 100 Hz and the maximum is 1000 Hz.

02. **void startmotor()**
The function is used to start the motor. 

03. **void setspeed_lin(float speed)**
The function sets the speed of the motor. 
> * **speed** - type: float - Speed of the motor to be set, Basically sets the duty cycle. -ve and +ve values rotates motor in opposite directions.

04. **void stopmotor()**
The function is used to stop the motor. 
