# Key Definitions
The HSR has two different power switches/buttons. Be aware that these play different roles in the power management of the HSR. This page uses consistent naming conventions but they may vary slightly in the official HSR documentation. More information is provided in the following sections below.

## 1. Main Power Switch
The HSR has a Main Power Switch, which is a rocker two-position switch on the top expansion board (underneath the top cover if it is on), labelled "Main Power".

## 2. Power Button
The HSR also has a power button, which is a press-down button that looks like a car engine-start button, located on the top expansion board (exposed through the top cover if it is on), labelled "POWER".

# Documentation

Documentation relating to the HSR Main Power Switch and general HSR start-up procedure is available online:
* [start-up instructions](https://docs.hsr.io/hsrb_user_manual_en/howto/on_off.html)
* [startup switch document](https://docs.hsr.io/hsrb_user_manual_en/_downloads/startup_switch_en.pdf)

The main power switch needs to be on to power up the HSR, and it is recommended that the main power switch is in the Off state when the HSR is not in use.

# Toyota Advice
Advice from an electrical engineer of HSR from the [HSR Q&A Question](https://github.com/orgs/HumanSupportRobot/discussions/15), on 8 Aug 2022:

The battery is not isolated physically from the power relay board, because the HSR uses MOS-FET to switch the circuit and not relay.
The battery will not be charged if the main power switch is turned off.

The main power switch is connected to the enable pin of the DC-DC converter on the power relay board.
So, if the main power switch is off, the power relay does not work. The battery charging circuit also does not work.

The charging system of HSR is the almost the same as laptop PC. Assuming the main power switch is On:
* If you plug the ACDC charger in HSR, the power relay board is up and charger circuit start to charging.
* The battery will be charged whether the robot is powered on or not (i.e., by pressing the power button), as long as the charger is connected.

The recommendation is to charge the robot whenever you use it, whether the robot is powered on or not. (Note: this is not allowed under ORI policy, as far as I am aware)

If the robot will not be used for a while, it is a good idea to disconnect the battery to prevent leak current from draining the battery.