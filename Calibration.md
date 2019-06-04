If Booster is purchased from Technosystem it was pre-calibrated at the factory. The following steps are not required. 

- Calibration takes place using the terminal exposed via the USB interface. 

- To calibrate use a 50 Ohm terminator that can safely dissipate 10 W. 

- `<channel number>` is 0...7

## Module current

Each RF Channel has a power stage amplifier that requires a proper current bias. This is calibrated as follows.   

1. Run `biascal <channel number> 50`.  

After these steps, you should see following result:  
`TODO ADD CLI OUTPUT`

## Output interlock calibration
An internal reference is compared with output power for this interlock. The internal reference is calibrated as follows. 

Supply 200 MHz RF to amplifier input at power level that results in amplifier output (P_out) of XX dBm.  Connect amplifier output SMA to 50 Ohm load.  

1. Set P_out = 23 dBm.
2. Run `intcal <channel number> 1 23.0`.
3. Set O_out to 35 dBm.
5. Run `intcal <channel number> 2 35.0`.

After these steps, you should see following result:     
`TODO ADD CLI OUTPUT`

## Output & Reverse power monitoring calibration
Supply 200 MHz RF to amplifier input at power level that results in amplifier output (P_out) of XX dBm. Connect amplifier output SMA to 50 Ohm load or leave open as instructed.  

1. P_out = 0 dBm into 50 Ohm load. 
2. Run `calpwr <channel number> 1 0.0`
3. P_out = 0 dBm into open load.
4. Run `calpwr <channel number> 3 0.0`
5. P_out = 35 dBm into 50 Ohm load. 
6. Run `calpwr <channel number> 2 35.0`
7. P_out = 35 dBm into open load. 
8. Run `calpwr <channel number> 4 35.0`

> After these steps, you should see following result:  
`TODO ADD CLI OUTPUT`

## Input interlock calibration
Supply 200 MHz RF to amplifier input at power level that results in amplifier output (P_out) of XX dBm.  Connect amplifier output SMA to 50 Ohm load.  

1. Set output interlock to safe level: `intv <channel number> 30`.
2. P_out = 3 dBm into 50 Ohm load. 
3. Run `cal <channel number> 0`

After these steps, you should see following result:  
`TODO ADD CLI OUTPUT`