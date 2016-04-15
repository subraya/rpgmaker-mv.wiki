###  Introduction

This plugin has three main goals:

1. allows you to fight with 5 members instead of 4

2. allows you to change the party's battle formation. In this pluguin, battle formations means how the party's sprites are arrange in the battle screen.

3. battle formations will also affect in-battle stats. Actors in the front line will have increased atk, mat ang agi, but will also have lower defenses. Actors in the back line will suffer the opposite effects.

### Screen caps

![](http://s30.postimg.org/j5ykumv3l/menu.png)

![](http://s9.postimg.org/55is3cedr/screen.png)

### Configurable parameters

- **Option Menu Name (default: 'Battle Formation')**

Text label for the main menu option.
 
- **Line Formation Name (default: 'Line')**

Text label for line formation.

- **X Formation Name (default: 'X-Formation')**

Text label for X formation.

- **V Formation Name (default: 'V-Formation')**

Text label for V formation.

- **Hide When Disabled (default: 'true')**

If true, the battle formation command on the main menu window will only be visible (and accessible) when the party has 5 members. If false, the command will be visible but disabled.

- **Allow Param Changes (default: 'true')**

If true, party members' on battle stats will change accordgin to the battle formation:

* Line formation: no changes.

* X Formation: random values between 0 and 10%. No changes for Actor1. Actors 2 and 3 have increased atk, mat and agi, but reduced def, mdf and luk. Viceversa for actors 4 and 5.

* V Formation: random values between 0 and 5%. No changes for Actors 2 and 3. Actor 1 has increased atk, mat and agi, but reduced def, mdf and luk. Viceversa for actors 4 and 5.

###Terms of use

- You must credit me if you are using this plugin
- You can use this plugin for non-commercial projects.
- You can use this plugin for commercial projects.
 
