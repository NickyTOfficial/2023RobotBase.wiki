The root directory is home to the classes that are high up on the class hierarchy. These are very important/highly used classes that control several other subsystems or commands. It helps keep things organized for future travelers. 

# Constants

Constants is a place for variables or methods that are referenced in the code multiple times in several different classes and may be changed (i.e. dimensions, limits, multipliers, etc.). It's a neat and tidy place to put things so the project doesn't get messy. 

# Main

It's just Main. We don't edit it because it's critical to the TimedRobot structure that WPILIb has made. 

# Robot 

This is where we add places to schedule tasks during certain parts of the match (teleop, autonomous, disabled). 

# RobotContainer

RobotContainer is a package where we put all the individual components of subgroups and commands into. It's like a box with buttons on it to do certain things, and those buttons are pressed by the Robot class when appropriate as mentioned above. We get all the objects sorted out, like controllers, swerve modules, and everything else so that the Robot class can get stuff done. 