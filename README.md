# AX-12A first experiments

Early Python scripts for the Dynamixel AX-12A servo. Later work is in [Dynamixel_AX-12A](https://github.com/chsonalipatra/Dynamixel_AX-12A).

| Script | What it does |
|---|---|
| `read_write.py` | Moves one motor between two positions and reads its position back |
| `Back-forth_move.py` | Moves one motor through a list of positions |
| `180123_2motorwith_pres-goalpos.py` | Moves two motors 100 steps from their current position |
| `Speed_Control.py` | Moves one motor to set angles at set speeds, using PyAX-12 |

The scripts are in the `Dynamixel_AX-12A/` folder. `Speed_Control.py` needs `pyax12`; the others need the Dynamixel SDK.

## Credits

`read_write.py` and `180123_2motorwith_pres-goalpos.py` are adapted from a ROBOTIS Dynamixel SDK example (Apache License 2.0). `Speed_Control.py` is adapted from a PyAX-12 demo by Jeremie Decock (MIT License).
