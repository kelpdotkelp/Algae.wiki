The following is a walkthrough of how to use device0. Before using the system, make sure the target is centered properly in the chamber.

**All distances, including .csv positions, need to be in millimeters.**

## Robot setup
device1 uses a custom designed cartesian robot. A few things to note about using it:

* Universal GCODE Sender (https://winder.github.io/ugs_website/) can be used to manually position the robot during set up. Set the baud rate to 9600.

* Be mindful of where the robot is on each axis when you center the target. Make sure there is enough room in each direction for the robot to move without colliding with its structure. For example, if you require 2cm of movement in the positive Y direction, make sure the Y axis can actually move +2cm in Y.

* Pay attention to the straightness of the string/material supporting the target, if it is slightly bent it will throw off where the target is located.

* The bracket the target mounts to is designed to be easily replaceable for using different targets and support techniques. 

* The coordinate system is defined in the following image. So, to move the target deeper into the chamber, the Z coordinate would be negative.

<a href="url"><img src="https://github.com/kelpdotkelp/Algae/assets/25126723/def34573-d350-4cd3-9799-40afca6fe8e5" height="512"></a>

* For centering in the XY plane, the Z axis has a hole a pencil can slide through. Using that and the 3D printed circular plate that fits over the chamber entrance you can center the robot then offset it in the X and Y directions by measuring the respective lengths of the protrusions beside the hole.

<a href="url"><img src="https://github.com/kelpdotkelp/Algae/assets/25126723/dd9247e4-bef1-40a5-ad7a-d4bba78c42a4" height="512"></a>

## Hardware setup
The VNA is connected via GPIB and its address is filled by default.

The robot connects via serial, click `Auto-Detect` to fill in which port it is on.

Once all device addresses are determined, click `Connect` to establish connections with them.

`Calibrate` allows the user to select which VNA calibration to use.
`Display Resources` will list all connected GPIB and serial devices.

## Positioning
Algae can either run individual scans or use the positioning robot. `Enabled` will toggle between modes. The working area refers to the physical dimensions of the imaging chamber. `Radius` is the radius of the chamber, and `Height` is the height (or depth) of the chamber. `Padding` is how much extra distance the target should leave from the edge of the chamber when moved to its maximum position. This is applied in the XYZ directions.

The target is assumed to be spherical, `Radius` will specify its radius. A list of positions are accepted as a `.csv` file of 3D points. The `.csv` file is formatted as:

`x0, y0, z0, x1, y1, z1, ...`

Newline characters are ignored.

## Output

`Output Directory Path`: Directory where the output data will be saved.

`Name`: The name of the output folder.

`Description`: Text that gets added to the description field of meta.json

## Data Format

Algae outputs the data in a single directory. Each scan is saved in the `.s24p` format, and a meta.json file is generated containing extra information.



