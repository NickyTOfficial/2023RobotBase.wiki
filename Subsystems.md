Subsystems is a place for object-oriented classes that will be utilized by code higher up in the hierarchy. 

# SwerveUnit

Does all the math that a individual swerve module needs to do, and accepts velocity and rotation variables in order to drive in the correct orientation. 

# SwerveGroup

Does all the math for multiple swerve modules and finds their correct positions and orients them to the field (if field drive is being used). 

# Accelerometer

Does some math to figure out robot acceleration and velocity. It's not 100% accurate (if it works) but it will probably get values close enough to work. 

# DisplacementCalculator

A class for measuring the distance the robot has traveled. I'm not sure how well it will work, but I want to test it to see if it does. Same warnings as the Accelerometer class. 

