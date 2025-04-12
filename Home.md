## Remote Controller Pinout

|Pin|Wire Position|Wire Colour|Description|
|:---:|:---:|:---:|:---|
|1|1|Red|GND|
|2|6|Green|Right|
|3|5|Black|Up|
|4|4|White|+ve|
|5|3|Blue|Down|
|6|2|Yellow|Left|
|7|7|Pink|Speed (+ve)|

Pins 1 and 7 connected with a 20 kΩ variable resistor

## Notes

* It somehow knows its position, because the automatic modes can go to 0, 30, 60, 90. 
  * Can we report these values too somehow?
* Idk how to open up the unit lol

## Power

> What's the max voltage that this device can take???

* It takes 4x AA, which is like 4x 1.5V = 6V DC
* Powering it through 5V DC seemed fine, we can use USB!
  * Idle ~ 7mA
  * Tilt ~ 150mA
  * Pan ~ 200mA
  * Pan-Tilt ~ 300mA (?)
* An ESP32 uses at least 80mA-ish, so it won't fit a standard USB port's power budget (500mA @ 5V)
  * Need like 5V 1A

## The same things

* Bescor MP101
* CamRanger MP-360

## The same work (ish)

> https://www.youtube.com/watch?v=7JUZWLJZEVM

* RC transmitter for remote
* Uses an MC14066B (4x bilateral switch) to short the pins (i.e. button press)