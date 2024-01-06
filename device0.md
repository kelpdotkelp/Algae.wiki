The following is a walkthrough of how to use device0. Before using the system, make
sure the target is centered properly in the chamber.

**All distances, including .csv positions, need to be in millimeters.**

## Hardware setup
The VNA and switches are connected via GPIB, their GPIB addresses are filled in by default.

The robot connects via serial, click `Auto-Detect` to fill in which port it is on.

Once all device addresses are determined, click `Connect` to establish connections with them.

`Display Resources` will list all connected GPIB and serial devices.

## Positioning
Algae can either run individual scans or use the positioning robot. `Enabled` will
toggle between modes. The working area refers to the physical dimensions of the imaging chamber. `Radius` is the radius of the chamber, from its center to the the antennas and `Padding` is how much extra distance the target should leave from the edge of the chamber when moved to its maximum position.

There are two target types to choose from, circular and rectangular. In rectangular mode, the minimum bounding disk is calculated around the target's outline. To input positions, random uniform 2D mode will generate a user-specified number of random points in the chamber. List mode accepts a `.csv` file of 2D points. The `.csv` file is formatted as:

`x0, y0, x1, y1, ...`

Newline characters are ignored.

`Orientation` adds to the meta data what angle the the target is at relative to the reference angle you are using.

## Output

`Output Directory Path`: Directory where the output data will be saved.

`Name`: The name of the output folder.

`Description`: Text that gets added to each .json files` description field.
 
## Data Format

Algae outputs the data for each S parameter in separate .json files. The data is stored as a dictionary containing keys formatted `txrx` where `tx` is the transmitting antenna and `rx` is the receiving one. For each `txrx` real and imaginary parts of the S parameter are stored in `real` and `imag` respectively. The index of the real and imaginary arrays corresponds to each frequency stored in `freqs`. For example, to get the S parameter at `freq[5]`, you would retrieve `real[5]`, and `imag[5]` for all `txtrx` pairs.