## Information
This feature enables the unlocking and locking of vehicles using a physical key.
Furthermore, the trunk can no longer be opened when the vehicle is locked.
If the user does not have a key in the inventory, he cannot unlock and lock the vehicle, but also cannot start the engine.

## Usage
### Components
* The component _ELIFE_VehicleLockComponent_ does not need to be added, as it has already been added to the _Vehicle_Base_ prefab.
* The component _ELIFE_VehicleKeyComponent_ does not need to be added, as it has already been added to the key prefab.
* User Actions:
  * User Actions for _GetIn_, _SwitchSeat_, _OpenVehicleStorage_ and _Engine_ don't have to be changed, as these are overwritten.
  * User Action for lock and unlock must be added like this:
    1. Open ActionsManagerComponent inside vehicle prefab (copy or overwrite)
    2. Drag _ELIFE_VehicleLockAction_ from `ELifeRPG > Configs > UserActions` onto _Additional Actions_.
    3. Fill _Parent Context List_ with desired _Action Contexts_ (e.g. _door_r01_, _door_l01_ and _starter_switch_)

<img src="https://user-images.githubusercontent.com/4083112/175376897-95ba5b72-cabd-4868-b8b9-08878538448e.png" alt="VehicleLockAction Configuration" />