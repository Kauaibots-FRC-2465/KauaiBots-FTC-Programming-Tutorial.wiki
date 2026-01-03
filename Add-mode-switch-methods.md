Now we are going to write the "mode switching" logic for our GenericMotorSubsystem.  We want this to happen "behind the scenes" as far as users of the subsystem are concerned.  This logic will handle the transition between Power, Velocity, and Position control, while ensuring the hardware has the correct PID coefficients and motor power.

* Below the restoreZeroPowerBehavior method, add:

&&& private void setMotorCoefficients(double positionP, double positionPower, double velocityP, double velocityF) { this.positionP = positionP; this.positionPower = positionPower; this.velocityP = velocityP; this.velocityF = velocityF; if(lastRunMode == RUN_TO_POSITION) motor.setPower(positionPower); motor.setPositionPIDFCoefficients(positionP); motor.setVelocityPIDFCoefficients(lastRunMode == RUN_USING_ENCODER ? velocityP : 0, 0, 0, velocityF); } &&&

Note the ternary operator in setVelocityPIDFCoefficients. As we discussed, when running in RUN_TO_POSITION, having a non-zero Velocity P can cause jitter. This logic ensures P is only active when we are actually in RUN_USING_ENCODER mode.

Implement mode-switching methods
We'll create three methods to switch the motor into our primary operating modes: RUN_WITHOUT_ENCODER (RWE), RUN_USING_ENCODER (RUE), and RUN_TO_POSITION (RTP).

Every time we switch modes, we need to do three things:

Restore ZPB: Ensure we start from our default braking/coasting state.

Gating: If we are already in the requested mode, don't send the command again.

Invalidate Caches: When we leave a mode, we can't be sure the hardware will remember the last value we sent. We must call invalidate() on the other mode caches so that the next time we switch back, the system is forced to send a fresh command.

Add the goRWE method:

&&& private void goRWE() { restoreZeroPowerBehavior(); if (lastRunMode == RUN_WITHOUT_ENCODER) return; motor.setMode(RUN_WITHOUT_ENCODER); lastRunMode = RUN_WITHOUT_ENCODER; lastRUEcps.invalidate(); lastRTPcounts.invalidate(); } &&&

Add the goRUE method:

&&& private void goRUE() { restoreZeroPowerBehavior(); if (lastRunMode == RUN_USING_ENCODER) return; lastRunMode = RUN_USING_ENCODER; motor.setMode(lastRunMode); setMotorCoefficients(positionP, positionPower, velocityP, velocityF); lastRWEpower.invalidate(); lastRTPcounts.invalidate(); } &&&

Finally, add the goRTP method. This one is special because RUN_TO_POSITION requires a target before you set the mode.

&&& private void goRTP(double rotations) { restoreZeroPowerBehavior(); if (lastRunMode == RUN_TO_POSITION) return; lastRTPcounts.cacheAndGate(rotations * countsPerRotation); motor.setTargetPosition(lastRTPcounts.getAsInt()); motor.setMode(RUN_TO_POSITION); lastRunMode = RUN_TO_POSITION; setMotorCoefficients(positionP, positionPower, velocityP, velocityF); lastRWEpower.invalidate(); lastRUEcps.invalidate(); } &&&

Notice that in goRTP, we use our lastRTPcounts cache to turn rotations into integer ticks before calling setTargetPosition. By invalidating the other caches during these transitions, we guarantee that our "gating" logic stays synchronized with the hardware's internal state.

Would you like me to help you write the Command factory methods that will utilize these mode-switchers to actually move the motor? */