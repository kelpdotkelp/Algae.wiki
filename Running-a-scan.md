# Output

`Output Directory Path` -> Directory where the output data will be saved.

`Name` -> The name of the output folder.

`Description` -> Text that gets added to each .json files' `description` field.


# Hardware setup

Each hardware item has an address field where you specify either its serial port or VISA address.

`Display Resources` -> Opens a window that lists all the address of all connected serial and VISA devices.

`Connect` -> Algae attempts to connect to each resource using the supplied addresses.

# Positioning

Settings for positioning are dependent upon which device Algae is controlling. 

## `device0` - 2D system

Center the target in the chamber and then press `Set Origin` to set the CNC's origin to that position.

### Working area

The working area refers to the physical dimensions of the scanning chamber. `radius` is the distance from the antennas to the center of the chamber,
and `padding` is a buffer distance from the antenna that target is not able to move into. For example if the padding is 20mm, then the target will always be at least 20mm from the antennas.

### Target type

The target type specifies the target's geometry which can be either circular or rectangular.

### Position type

`Random uniform 2D` -> Moves the target to random points in the XY plane.

`List` -> The user can input a .csv file containing a list of points. The .csv file is formatted as:
```
x0, y0,
x1, y1,
...
```
Newline characters are ignored.

# Data format

## JSON

Used by `device0`.

Algae outputs the data for each S parameter in a separate .json file.
The data is stored as a dictionary containing keys formatted as `txrx` where `tx` is the transmitting antenna and `rx` is the receiving one.
For each `txrx` real and imaginary parts of the S parameter are stored in `real` and `imag` respectively. The index of the real and imaginary arrays corresponds to each frequency stored in `freqs`. For example, to get the S parameter at `freq[5]` you would retrieve `real[5]` and `imag[5]` for all `txrx` pairs.