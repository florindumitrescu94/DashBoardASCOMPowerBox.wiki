# Version 1

This is the first version of the power box I've designed and build and it has it's shortcomings, but it is still very usable and uses fewer parts. Safety, however, is overlooked in this version, so it is advisable to consider version 2 of the board. 

## Bill Of Materials
***

1 x Arduino Nano board<br>
2 x IR2905 SMD N-MOSFET Transistors<br>
1 x JQC-3FF-S-Z 5V Relay<br>
1 x DHT22 temperature sensor module<br>
1 x ACS712 current sensor module with the range of your choice (we will expand on this below)<br>
1 x S8050(J3Y) SMD NPN transistor<br>
5 x 5.5x2.1 DC Jacks (board mounted or panel mounted)<br>
2 x RCA/Phono plugs (board mounted or panel mounted)<br>
1 x 1N4007 TH (through-hole) diode<br>
1 x 1N4148 SMD diode<br>
1 x 470uF TH capacitor<br>
1 x 100nF SMD capacitor<br>
1 x 1n SMD capacitor<br>
3 x 10k ohms SMD resistors<br>
1 x 100k ohms SMD resistor<br>
2 x 100 ohms SMD resistors<br>
1 x 510 ohms SMD resistor<br>
1 x 3.3k ohms SMD resistor<br>
1 x 3mm TH Red LED<br>


## Schematic
![](https://private-user-images.githubusercontent.com/16653100/299778991-1a9b26e9-b54e-47ae-b7e0-ee424dd57b13.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDYzNzIzODYsIm5iZiI6MTcwNjM3MjA4NiwicGF0aCI6Ii8xNjY1MzEwMC8yOTk3Nzg5OTEtMWE5YjI2ZTktYjU0ZS00N2FlLWI3ZTAtZWU0MjRkZDU3YjEzLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAxMjclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMTI3VDE2MTQ0NlomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTQxYTdlZGMzYWViZmYyOWMwZGY5YmE1ODU5YThmYTFlYTk3ZDU4ZWUzNWFlOWE2MGFhN2E0ZTQ0Y2IzOTdhZjYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.vVZEg32iZ0fvdBzdhTT4GvFmzrZyFpqjrA2wpMw_mUk)

# Version 2 - WORK IN PROGRESS, DO NOT USE THIS BOARD OR SOFTWARE YET!

This version has the added benefit of having fuses on the input and each output, a P-MOSFET reverse voltage protection, and one to replace the relay, for further miniaturization and prolonged lifespan, the option to add two DS18B20 temperature sensors for dew-heater automation and better input and output filtration, with 1mH inductors and 100nF capacitors.

## Bill Of Materials

1 x Arduino Nano board<br>
2 x IRRL2905 SMD N-MOSFET Transistors<br>
2 x IRFR5305 SMD P-MOSFET Transistor <br>
1 x DHT22 temperature sensor module<br>
1 x ACS712 current sensor module with the range of your choice (we will expand on this below)<br>
1 x S8050(J3Y) SMD NPN transistor<br>
5 x 5.5x2.1 DC Jacks (board mounted or panel mounted)<br>
2 x RCA/Phono plugs (board mounted or panel mounted)<br>
5 x 1mH TH inductors<br>
1 x 470uF TH capacitor<br>
6 x 100nF SMD capacitor<br>
1 x 1n SMD capacitor<br>
5 x 10k ohms SMD resistors<br>
2 x 4.7k ohms SMD resistors <br>
1 x 100k ohms SMD resistor<br>
2 x 100 ohms SMD resistors<br>
1 x 3.3k ohms SMD resistor<br>
2 x DS18B20 temperature sensors (optional)
2 x 3.5mm female mono audio jacks (board mounted or panel mounted) (optional, for the NTC thermistors)
2 x 3.5mm male mono audio jacks (optional, for the NTC thermistors)
1 x 3mm TH Red LED<br>

**ATTENTION! The driver and arduino code is compatible with both versions of the board, but you will need to chose the board version and if you are using the temperature probes in the ASCOM chooser driver setup. More on this later.**

## Schematic 
![image](https://github.com/florindumitrescu94/DashBoardASCOMPowerBox/assets/16653100/81263b03-baff-4ead-9898-abdb9f14951f)



