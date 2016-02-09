dev-navx branch build status: [![Build Status](https://travis-ci.org/Chantilly612Code/612-2016.svg?branch=dev-navx)](https://travis-ci.org/Chantilly612Code/612-2016)

NavX subsystem is meant to be a wrapper for the AHRS class in the navx library. Access NavX methods through the navx object (ex. navx.GetYaw()). Additional methods will be added to subsystem for enhancement.

More information found here: [http://www.pdocs.kauailabs.com/navx-mxp/](http://www.pdocs.kauailabs.com/navx-mxp/)

API available here: [http://www.kauailabs.com/public_files/navx-mxp/apidocs/c++/](http://www.kauailabs.com/public_files/navx-mxp/apidocs/c++/)

WORK IN PROGRESS!
The useful  
methods(If you find more useful methods put them here )  
* AHRS::GetPitch (float)
*  	Returns the current pitch value (in degrees, from -180 to 180) reported by the sensor.
* Returns 0 if not changed  from the last recording. 
* AHRS::GetRoll (float)
*  	Returns the current roll value (in degrees, from -180 to 180) reported by the sensor.Returns 0 if not changed  from the last recording. 
* AHRS::GetYaw (float)
*  	Returns the current yaw value (in degrees, from -180 to 180) reported by the sensor.Returns 0 if not changed  from the last recording. 
* AHRS::GetCompassHeading (float)
*  	Returns the current tilt-compensated compass heading value (in degrees, from 0 to 360) reported by the sensor.
* void AHRS::ZeroYaw()
* Sets the user-specified yaw offset to the current yaw value reported by the sensor.
* This user-specified yaw offset is automatically subtracted from subsequent yaw values reported by the getYaw() method.

