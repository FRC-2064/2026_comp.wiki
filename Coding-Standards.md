## Naming Conventions
- Classes: `PascalCase` | `SwerveSubsystem`, `ArmConstants`
- Variables: `camelCase` | `leftFrontMotor`, `targetAngle`
- Constants: `UPPER_SNAKE_CASE` | `MAX_SPEED`, `ARM_MOTOR_ID`
- Enums: `PascalCase` for the enum type, `UPPER_SNAKE_CASE` for the values

```java
public enum ClimbState {
  OPEN,
  CLOSED,
  CLAMPED
}
```

## Constants
All magic numbers, motor ids, pid values, physical measurements, belong in a constants file. A constants file should be created per 'main' subsystem. For example, we should have a `ShooterConstants.java` that contains the constants for the three shooter subsystems.

## Vendor Dependencies
These are managed by wpilib. Only add vendors that are needed.