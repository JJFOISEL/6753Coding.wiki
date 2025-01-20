# Subsystems
_Located at_ `/subsystems`

## DriveSubsystem.java
This subsystem is the primary subsystem responsible for driving the robot, both in TeleOp and Auton. The difference between this and the secondary driving subsystem, `MAXSwerveModule.java` is that the latter is primarly used to interpret values from the drive motor encoders to send to other parts of the robot's code, such as `DriveSubsystem/java`.

### Code Snippet: Lines 1-29
```
// Copyright (c) FIRST and other WPILib contributors.
// Open Source Software; you can modify and/or share it under the terms of
// the WPILib BSD license file in the root directory of this project.

package frc.robot.subsystems;

import com.pathplanner.lib.auto.AutoBuilder;
import com.pathplanner.lib.config.PIDConstants;
import com.pathplanner.lib.config.RobotConfig;
import com.pathplanner.lib.controllers.PPHolonomicDriveController;
// import edu.wpi.first.wpilibj.ADIS16470_IMU;
import com.studica.frc.AHRS;

import edu.wpi.first.math.geometry.Pose2d;
import edu.wpi.first.math.geometry.Rotation2d;
import edu.wpi.first.math.kinematics.ChassisSpeeds;
import edu.wpi.first.math.kinematics.SwerveDriveKinematics;
import edu.wpi.first.math.kinematics.SwerveDriveOdometry;
import edu.wpi.first.math.kinematics.SwerveModulePosition;
import edu.wpi.first.math.kinematics.SwerveModuleState;
import edu.wpi.first.wpilibj.DriverStation;
import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;
import edu.wpi.first.wpilibj2.command.RunCommand;
import edu.wpi.first.wpilibj2.command.SubsystemBase;
import frc.robot.Robot;
import frc.robot.Constants.DriveConstants;
import frc.robot.Constants.ModuleConstants;
```

These liens of code import other Java coding files necessary to code the robot, both written by us and other code libraries.
For Example, in Line 12,
`import com.studica.frc.AHRS`
this specific import is used to draw external code that interprets our robot's NavX gyro, useful for keeping our robot's position and rotations known between sessions where the robot turns on.

### Code Snippet: Lines 30-51
```
public class DriveSubsystem extends SubsystemBase {
  // Create MAXSwerveModules
  private final MAXSwerveModule m_frontLeft = new MAXSwerveModule(
      DriveConstants.kFrontLeftDrivingCanId,
      DriveConstants.kFrontLeftTurningCanId,
      DriveConstants.kFrontLeftChassisAngularOffset);

  private final MAXSwerveModule m_frontRight = new MAXSwerveModule(
      DriveConstants.kFrontRightDrivingCanId,
      DriveConstants.kFrontRightTurningCanId,
      DriveConstants.kFrontRightChassisAngularOffset);

  private final MAXSwerveModule m_rearLeft = new MAXSwerveModule(
      DriveConstants.kRearLeftDrivingCanId,
      DriveConstants.kRearLeftTurningCanId,
      DriveConstants.kBackLeftChassisAngularOffset);

  private final MAXSwerveModule m_rearRight = new MAXSwerveModule(
      DriveConstants.kRearRightDrivingCanId,
      DriveConstants.kRearRightTurningCanId,
      DriveConstants.kBackRightChassisAngularOffset);
```

These files reference the build of each MAXSwerveModule from that file. The first line of the snippet is the general build of what kind of Java type the file will be, naming it `DriveSubsystem` and declaring it as an extension of the `SubsystemBase` type.

For the explanation of the MAXSwerveModule Parameters, skip to the `MAXSwerveModule.java` subsystem breakdown. For now, know that references to `DriveConstants` are imported in Line 34, as part of a sub-class of `Constants.java`. Additionally, obviously each MAXSwerveModule defined here represents a corner of the base robot chassis, referring each to a X-Position side and a Y-Position side. the values with a 'k' and 'CanId' inside of them refer to the specific driving AND turning motor encoder IDs, defined in Constants, letting the robot know which motor to control with that specific MAXSwerveModule. Lastly, the `kChassisAngularOffset`, also defined in Constants, refer to the Angular Position offsets 

### Code Snippet: Lines 52-55
```
 // The gyro sensor
 // private final ADIS16470_IMU m_gyro = new ADIS16470_IMU();
    private final AHRS m_gyro = new AHRS(AHRS.NavXComType.kMXP_SPI);
```

These lines, somewhat out-of-place compared to the rest of `DriveSubsystem.java`, are nothing more than simply initializing our gyro, `m_gyro`, telling it what kind of gyro it is (NavX2) and what port on the NavX2 to use (kMXP_SPI). 

### Code Snippet: Lines 56-66
```
// Odometry class for tracking robot pose
  SwerveDriveOdometry m_odometry = new SwerveDriveOdometry(
      DriveConstants.kDriveKinematics,
      Rotation2d.fromDegrees(-m_gyro.getAngle()),
      new SwerveModulePosition[] {
          m_frontLeft.getPosition(),
          m_frontRight.getPosition(),
          m_rearLeft.getPosition(),
          m_rearRight.getPosition()
      });
```

The robot's odometry -  the process of determining the position and orientation of a robot or vehicle by analyzing data from its motion sensors, such as wheel encoders, gyroscopes, or accelerometers - is defined in this segment, using the pre-written WPILib class `SwerveDriveOdometry` to create it. Using our four previously written MAXSwerveModules, we are able to define `m_odometry` using our `kDriveKinematics` defined from `DriveConstants`, the inverse of the `m_gyro` angle (now in degrees), and the new `SwerveModulePosition` constructed from the position of all four MAXSwerveModules.

