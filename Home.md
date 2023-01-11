# Balance Robot 
These go in the *Balance* command. We set the gyro pitch as a sensor and start the position loop with a setpoint of zero degrees. Once started it will just keep balancing until another command requiring the drivetrain gets executed.  The motors will switch back to use the encoders when the command gets interrupted.

    public Balance(Drivetrain drivetrain) {
        this.addRequirements(drivetrain);
        m_drivetrain = drivetrain;
    }
    
    // Switch over to gyro pitch as a sensor and start the loop
    @Override
    public void initialize() {
        super.initialize();       
        m_drivetrain.setPIDSlot(0);
        m_drivetrain.setPigeonSensors();
        m_drivetrain.disableMotorSafety(); 
        m_drivetrain.setPosition(0);   
    }

    // Keep this command running until it gets overridden
    @Override
    public boolean isFinished() {
        return false;
    }

    // Set everything back
    public void end(boolean interrupted) {
        super.end(interrupted);
        m_drivetrain.setPIDSlot(1);
        m_drivetrain.setIntegratedSensors();
        m_drivetrain.enableMotorSafety();   
    }    

These go in the Drivetrain.

    // Revert back to the integrated sensors (encoders)
    public void setIntegratedSensors() {
        // Configure the motors
        for (TalonFX fx : new TalonFX[] { m_leftLeader, m_leftFollower, m_rightLeader, m_rightFollower }) {    
          // Use 1-to-1 coefficient for the encoders.
          fx.configSelectedFeedbackCoefficient(1);
          fx.configSelectedFeedbackSensor(FeedbackDevice.IntegratedSensor); 
        }
    }

    // Use Gyro Pitch as the sensor
    public void setPigeonSensors() {
        // Configure the motors
        for (TalonFX fx : new TalonFX[] { m_leftLeader, m_rightLeader}) { 
   
          // Configure the RemoteSensor0 and set it to the Pigeon pitch source
          fx.configRemoteFeedbackFilter(m_pigeon.getDeviceID(), 
                                        RemoteSensorSource.Pigeon_Pitch, 
                                        0);
          fx.configSelectedFeedbackSensor(FeedbackDevice.RemoteSensor0);
 
          // Convert Pitch to tenths of a degree
          fx.configSelectedFeedbackCoefficient(3600.0 / DrivetrainConstants.kPigeonUnitsPerRotation);                                     
        }
    }

    public void setPIDSlot(int slot) {
        int PID_PRIMARY = 0;
        m_leftLeader.selectProfileSlot(slot, PID_PRIMARY);
        m_rightLeader.selectProfileSlot(slot, PID_PRIMARY);
    }

    // Controls to the setpoint using the internal feedback sensor
    public void setPosition(double setpoint) {
        this.leftLeader.set(ControlMode.Position, setpoint);
        this.rightLeader.set(ControlMode.Position, setpoint);
        this.diffDrive.feed();
    }
