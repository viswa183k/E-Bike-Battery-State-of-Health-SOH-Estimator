# E-Bike Battery State-of-Health (SOH) Estimator

This project estimates the State-of-Health (SOH) of an e-bike battery using live current and voltage data along with a simple cycle-count model. The algorithm combines coulomb counting with a voltage-sag proxy to provide a practical SOH score for maintenance planning and reliability tracking.

## Features
- Live current and voltage measurement (INA219)
- Simple cycle counting for aging indication
- SOH score to reflect degradation trend
- Useful for e-bike battery diagnostics and testing

## Hardware Required
- Arduino board
- INA219 current/voltage sensor
- E-bike battery (bench-tested)
- Proper isolation and safety wiring

## Notes
- This is a prototype SOH model for learning and diagnostics.
- Real SOH estimation requires advanced impedance spectroscopy and temperature models.

---

👨‍💻 **Author:** K.Viswanadh
