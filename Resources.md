# Resources
1. [Basic FRC specific controls](https://docs.google.com/presentation/d/1J_cNHJtmo5FXehQWKz0GYyX7hseriEjspWsmvruWrfE/edit)
 and Source Control (fundamental skills for everyone)
    1. Deploying code
        1. Ensure the driver station is connected to the robot
        2. Click the WPILib icon in VS Code and select ‘Deploy robot code’
    2. Selecting an auto on the dashboard
    3. Driver station
        1. Enable/disable, Enter key to disable, space bar to E-stop, []\ to enable
        2. Checking connection with joystick(s)
        3. Reboot roborio, restart robot code
    4. Switching branches (should make a slideshow or demo)
        1. Stash (name the stash after the feature), delete, or push code prior to switching branches
        2. Select the desired branch in VS Code
2. Intro to Java: 
    1. [The Syntax](https://docs.google.com/presentation/d/1eI8oXefuQbDxYJzYw25bXG4uERaUcO0aUsfWMMt91iE/edit)
    2. [Arrays, List, and Loops](https://docs.google.com/presentation/d/1RjbP7kOJsRCXc2UecHFk7viLxhe5BZS4enYNo70ccPU/edit)
    3. [Inheritance/Object Oriented Programming](https://docs.google.com/presentation/d/1xDq9nFMr_PhusuSdNgwmInxr6TcUgVSs/edit?)
    4. [Interface vs abstract class in Java C#](https://www.youtube.com/watch?v=uA_6W4aWRFg)
3. Setting things up: 
    1. Navigate to the Setup tab and follow those instructions
4. How to: Version Control and Github
    1. https://docs.google.com/document/d/1jpstPbt9awjojtIP27jCpX0WUaBoN5ymXzwAwcbX940/edit?tab=t.0
    2. [Style guide](https://github.com/WHS-FRC-3467/Skip-5.16/wiki/Style-Guide)
5. Command based
    1. An intro to the [command based architecture](https://docs.google.com/presentation/d/1bGti8Jgw3cjR8cbE6YocEU9AG4HGc3qE/edit). Note that the drivetrain, "OI" and button slides are not consistent with our code structure.
    2. Commands, Pneumatics, and Sensors - https://docs.google.com/presentation/d/1YnBKGaSgxsYTVm1yOZKIObG_s6FGDgBa/edit?
    3. Subsystems - what they are, what they do, and how to set up a subsystem
    4. Swerve Drivebase - [our Javadoc](https://whs-frc-3467.github.io/Skip-5.16/frc/robot/subsystems/drive/package-summary.html)
6. Our FRC code structure
    1. Map/diagram of our pre-2025 codebase structure  (To be written)
    2. Map/diagram of our current codebase structure: ![diagram by Slopbot](https://raw.githubusercontent.com/wiki/WHS-FRC-3467/Skip-5.16/Skip-5-16-diagram.png)
7. Hardware
    1. Control Systems [Overview](https://docs.google.com/presentation/d/1oH3wrf4kHmVhaoksdAQJp5-983UHT3cuqbSJLaz6AGw/edit?slide=id.g1ed269bbcad_0_10#slide=id.g1ed269bbcad_0_10)- understand the basics of the hardware
    2. Imaging the RoboRIO: #7 on [Setting Up your IDE and RoboRIO](https://docs.google.com/document/d/1k1FCyYKPsgIJWPmhvgV1pbOFIdoyl16wkhBgiX5z_BI/edit?tab=t.0)
    3. [FRC Networking](https://docs.google.com/document/d/1CJeVYh6bvBRyAY72Z6OJVsYMy-I3ixPZbo5IJaUc58s/edit?tab=t.0)
    4. Motors, Sensors, and our implementation(https://github.com/WHS-FRC-3467/Skip-5.16/wiki/Devices)
    5. Mechanisms - see the Mechanisms tab
    6. [Introduction to PID (Proportional-Integral-Derivative) control](https://www.youtube.com/watch?v=tFVAaUcOm4I&t=1092s&pp=ygUac2hhd24gaHltZWwgcGlkIGNvbnRyb2xsZXI%3D)
    7. Xbox controller
8. How to: read/use documentation
    1. [What is documentation](https://gcdi.commons.gc.cuny.edu/2022/10/18/reading-documentation-a-practical-approach-for-beginners/)
    2. https://how-to.dev/how-to-read-the-documentation
    3. I find Steps 3 and 5 of this (more) important: https://learncodethehardway.com/blog/25-how-to-read-programmer-documentation/
    4. Link to FRC resources: https://frc.sh/
9. Pathplanner & [Autonomous Mode](https://github.com/WHS-FRC-3467/Skip-5.16/wiki/Autos)
    1. Pathplanner [GUI Docs](https://pathplanner.dev/gui-editing-paths-and-autos.html#paths)
        1. This is where we make individual paths for the robot to follow
    2. Pathplanner [Lib Docs](https://pathplanner.dev/pathplannerlib.html)
        1. Needed for setting autonomous stuff that involves pathplanner (see our code and this documentation)
    3. Pathplanner [Java API](https://pathplanner.dev/api/java/)
10. AdvantageScope, AdvantageKit, and IO layering
    1. [Navigation](https://docs.advantagescope.org/overview/navigation/)
    2. [Connect AdvantageScope to Robot or sim](https://docs.advantagescope.org/overview/live-sources/)
    3. [Logs, logs, logs](https://docs.advantagescope.org/overview/log-files/)
    4. [Updating layouts](https://github.com/WHS-FRC-3467/Skip-5.16/wiki/Advantage-Scope-Layouts)
11. Vision
    1. Photonvision Docs - https://docs.photonvision.org/en/latest/index.html
    2. Our wiki's [Vision tab](https://github.com/WHS-FRC-3467/Skip-5.16/wiki/Vision)


## Lynx Library of Knowledge
https://docs.lynkrobotics.org/programming/index.html#gsc.tab=0

## Bunch of Public 2025 Code Repos
https://www.chiefdelphi.com/t/i-actually-scraped-github-to-get-3310-public-2025-code-repos/505706