Camera Streams: [mjpg:http://roboRIO-3786-FRC.local:1181/?action=stream, mjpg:http://172.22.11.2:1181/?action=stream]

Error message: 

7:23:06.221 PM
Error at edu.wpi.first.wpilibj.RobotBase.main(RobotBase.java:249): ERROR Unhandled exception: java.lang.UnsatisfiedLinkError: edu.wpi.cscore.CameraServerJNI.grabSinkFrameTimeout(IJD)J at [edu.wpi.cscore.CameraServerJNI.grabSinkFrameTimeout(Native Method), edu.wpi.cscore.CvSink.grabFrame(CvSink.java:56), edu.wpi.cscore.CvSink.grabFrame(CvSink.java:47), org.usfirst.frc.team3786.robot.subsystems.GearTargetFinder.acquireVisionInput(GearTargetFinder.java:64), org.usfirst.frc.team3786.robot.vision.VisionUtil.getTargetPositionToGearTarget(VisionUtil.java:76), org.usfirst.frc.team3786.robot.commands.auto.KyleGearPlaceWithVisionAndGyros.execute(KyleGearPlaceWithVisionAndGyros.java:63), edu.wpi.first.wpilibj.command.Command.run(Command.java:243), edu.wpi.first.wpilibj.command.CommandGroup._execute(CommandGroup.java:233), edu.wpi.first.wpilibj.command.Command.run(Command.java:242), edu.wpi.first.wpilibj.command.Scheduler.run(Scheduler.java:206), org.usfirst.frc.team3786.robot.Robot.autonomousPeriodic(Robot.java:157), edu.wpi.first.wpilibj.IterativeRobot.startCompetition(IterativeRobot.java:117), edu.wpi.first.wpilibj.RobotBase.main(RobotBase.java:247)] ERROR  1  ERROR Unhandled exception: java.lang.UnsatisfiedLinkError: edu.wpi.cscore.CameraServerJNI.grabSinkFrameTimeout(IJD)J at [edu.wpi.cscore.CameraServerJNI.grabSinkFrameTimeout(Native Method), edu.wpi.cscore.CvSink.grabFrame(CvSink.java:56), edu.wpi.cscore.CvSink.grabFrame(CvSink.java:47), org.usfirst.frc.team3786.robot.subsystems.GearTargetFinder.acquireVisionInput(GearTargetFinder.java:64), org.usfirst.frc.team3786.robot.vision.VisionUtil.getTargetPositionToGearTarget(VisionUtil.java:76), org.usfirst.frc.team3786.robot.commands.auto.KyleGearPlaceWithVisionAndGyros.execute(KyleGearPlaceWithVisionAndGyros.java:63), edu.wpi.first.wpilibj.command.Command.run(Command.java:243), edu.wpi.first.wpilibj.command.CommandGroup._execute(CommandGroup.java:233), edu.wpi.first.wpilibj.command.Command.run(Command.java:242), edu.wpi.first.wpilibj.command.Scheduler.run(Scheduler.java:206), org.usfirst.frc.team3786.robot.Robot.autonomousPeriodic(Robot.java:157), edu.wpi.first.wpilibj.IterativeRobot.startCompetition(IterativeRobot.java:117), edu.wpi.first.wpilibj.RobotBase.main(RobotBase.java:247)]  edu.wpi.first.wpilibj.RobotBase.main(RobotBase.java:249)  acquireVisionInput called  0.24291989700000002  State: 0.  curr: 114.257662, next: 0.0 



Links
* FRC tips on getting distance and identifying targets: http://wpilib.screenstepslive.com/s/4485/m/24194/l/288985-identifying-and-processing-the-targets

* FRC Strategies for vision programming [https://wpilib.screenstepslive.com/s/4485/m/24194/l/682117-strategies-for-vision-programming](https://wpilib.screenstepslive.com/s/4485/m/24194/l/682117-strategies-for-vision-programming)

* 2017 FRC vision examples [https://wpilib.screenstepslive.com/s/4485/m/24194/l/682952-2017-vision-examples](https://wpilib.screenstepslive.com/s/4485/m/24194/l/682952-2017-vision-examples)


* FRC Vision docs [https://wpilib.screenstepslive.com/s/4485/m/24194/c/194953](https://wpilib.screenstepslive.com/s/4485/m/24194/c/194953)

[https://github.com/WPIRoboticsProjects/GRIP](https://github.com/WPIRoboticsProjects/GRIP)

* GRIP example: [Find the yellow square](https://github.com/WPIRoboticsProjects/GRIP/wiki/Tutorial:-Find-the-yellow-square!)

* [Processing images for the 2017 game](http://wpilib.screenstepslive.com/s/4485/m/24194/l/683625-processing-images-from-the-2017-frc-game)

* [Using GRIP code in a robot](http://wpilib.screenstepslive.com/s/4485/m/24194/l/674733-using-generated-code-in-a-robot-program)

* [VisionRunner](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/vision/VisionRunner.html)

