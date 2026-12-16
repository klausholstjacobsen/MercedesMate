# Mercedes Logger

Vehicle telemetry monitoring and analytics context covering driving trips, charging behavior, battery health, and standby parking drain.

## Language

**Trip**:
A continuous driving episode bounded by a single ignition-on cycle of at least 0.2 kilometers and at least 1 minute.
_Avoid_: Drive, journey, ignition cycle

**Parking Session**:
A continuous stationary period with ignition off, not charging, and not preconditioning lasting at least 15 minutes during which standby battery loss is measured.
_Avoid_: Idle interval, parked period

**Charging Session**:
A continuous period of energy delivery to the high-voltage battery lasting at least 2 minutes (or gaining at least 1% state of charge), classified as AC or DC by charging power and coupler type.
_Avoid_: Charge event, recharge cycle

**Driving Efficiency**:
Energy consumed per 100 kilometers driven, expressed in kilowatt-hours per 100 kilometers (kWh/100km).
_Avoid_: Consumption rate, Wh/100km

**Standby Drain**:
Loss of battery state of charge while the vehicle is parked and not charging or preconditioning, excluding active driving consumption and range-estimator fluctuations.
_Avoid_: Vampire drain, phantom drain, idle loss

**Implied Full Range**:
Estimated 100% electric range extrapolated from the vehicle's reported electric range and current state of charge.
_Avoid_: Projected range, max range
