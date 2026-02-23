## Pathplanner
Docs: https://pathplanner.dev/home.html

### Paths in PathPlanner GUI
#### Best practices
* Always create blue side autos - we can flip to red alliance later.
* Link waypoints and no pointy tangents - that way there isn't jolting when the robot moves from one path to the next.
* If one path has an end velocity, the next path ought to have an equal starting velocity - magnitude and direction.
* If a right side path is perfectly symmetrical to the left side equivalent, just use the left side one (we mirror in code).

## Autos in Code
### Rethinking our Approach to Autonomous Mode
Pathplanner is a wonderful tool for generating bezier curves for the robot to follow, and we’ve been using it for years to build paths and autos. However, it is not as convenient when having to fix the command logic in one (or more!) autonomous routines: previously, we organized our autonomous runs in the Pathplanner interface, but ran into a few key issues:
* Mixing and matching the paths and commands in Pathplanner has had its difficulties. We figured that it would be easier to customize our auto routines by doing it in code.
* Each type of auto was its own separate routine in Pathplanner. While our mirror utilities helped us have consistency between left/right symmetry, what if a specific type of auto we had has more than two variants?
* It also didn’t solve the problem of wanting larger command groupings that involved paths within them, and so it began to make more sense to simply take the whole auto out of Pathplanner.

### Pros of our new command structure
* Easier to change autos
* Each auto is a subclass of our AutoRoutine, and represents a specific type of auto. For example, the PreloadAuto class represents three simple drive and shoot preload auto routines, where we can choose the side (LEFT, CENTER, RIGHT), based on a StartPosition that we pass into it.
* Our AutoRoutine extends SequentialCommandGroup, so each one of our autos (subclass of AutoRoutine) adds its commands to itself. 
* Our auto code still mirrors paths as necessary to reduce the manual path tweaking in Pathplanner.
* Also, there is no need to switch between windows unless changing a path’s waypoint, which is convenient.

### AutoCommands
Follows the DRY (Don’t Repeat Yourself) principle of programming.
Our new Modular AutoCommands class contains a handful of command groupings, key big command groups that coordinate one to many subsystems to achieve an autonomous task. They fit easily into each auto’s loading of commands, allowing for a quicker very-high level scan of what the auto is doing.

Additionally our FuelCommands class is like the next step after AutoCommands. It contains the command groupings that exist to handle the processing of fuel - small but important building blocks of an autonomous routine. For example, stageFuel() feeds the tower until one of the LaserCANs is tripped to increase hopper capacity, and it can be used by any one of our autos.
