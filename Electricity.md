# Electricity
The electricity in the capsule works very similar to the [ISS electrical safety system](https://space.stackexchange.com/questions/34966/how-does-electrical-safety-system-work-on-iss). There is one **Power Supply**, to which every generator and electrical device is plugged. It computes the amount of electricity received from solar panels and then distributes it over devices.

Every electrical device should include a Power Socket script, which connects the device to the power supply at the start of the game. It requires setting up the **Priority** value, where 0 means the highest priority.

If the demand for power is higher than the amount of received power, power supply shuts down the devices with the lowest priority (the highest **Priority** value)