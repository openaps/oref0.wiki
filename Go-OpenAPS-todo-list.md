todo list for integrating ecc1's medtronic Go package into OpenAPS:

# JSON formatting:
## mdt:
* -basal
* -battery
* -carbratios
* -carbunits
* -clock
* -glucoseunits
* -history?
* -model
* -pumpid
* -reservoir
* -sensitivities
* -settings
* -status
* -targets
* -tempbasal

## pumphistory:
* -pumphistory

# Pump commands:
## mdt:
* -bolus
* -button
* -execute?
* -setclock
* -settempbasal
* -suspend
* -resume
* -rssi
* -wakeup