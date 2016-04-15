 /*:
 * @plugindesc Add a fifth member for battles and change the party's battle formation both visually and stat-wise
 * @author subraya
 * @version 1.0.0
 *
 * @param ---Labels---
 * @default

 * @param Option Menu Name
 * @desc Text label for the main menu option.
 * @default Battle Formation
 
 * @param Line Formation Name
 * @desc Text label for line formation.
 * @default Line
 
 * @param X Formation Name
 * @desc Text label for X formation.
 * @default X-Formation
 
 * @param V Formation Name
 * @desc Text label for V formation.
 * @default V-Formation
 
 * @param ---Functionality---
 * @default

 * @param Hide When Disabled
 * @desc true - hide, false - disabled
 * @default true

 * @param Allow Param Changes
 * @desc true - allow, false - no
 * @default true

 * @help
 * --------------------------------------------------------
 * --------------------------------------------------------
 * INTRODUCTION
 * --------------------------------------------------------
 * --------------------------------------------------------
 *
 * This plugin has three main goals:
 * 1: allows you to fight with 5 members instead of 4
 *
 * 2: allows you to change the party's battle formation. In this pluguin, battle formations means how the party's sprites
 * are arrange in the battle screen.
 *
 * 3: battle formations will also affect in-battle stats. Actors in the front line will have increased atk, mat ang agi, but will
 * also have lower defenses. Actors in the back line will suffer the opposite effects
 *
 * --------------------------------------------------------
 * --------------------------------------------------------
 * DISCLAIMER
 * --------------------------------------------------------
 * --------------------------------------------------------
 *
 * I made this pluguin because my game needed 5-member battles. Instead of looking for someone else's plugin or waiting for someone
 * to do it, I just thought of it as a programming exercise to get into JavaScript and RPGMaker. So I don't know if there is another plugin like
 * it. If there is and it's better, go for it.

 * Adding a fifth member was quite easy. Once I did it, I remembered the SNES's game 'Sailor Moon Another Story' and took the battle
 * formations idea from it.
 *
 * --------------------------------------------------------
 * --------------------------------------------------------
 * DEPENDENCIES
 * --------------------------------------------------------
 * --------------------------------------------------------
 *
 * This plugin has no dependendies.
 *
 * --------------------------------------------------------
 * --------------------------------------------------------
 * PARAMETERS
 * --------------------------------------------------------
 * --------------------------------------------------------
 *
 * -- Option Menu Name: Text label for the main menu option.
 * -- Line Formation Name: Text label for the line battle formation.
 * -- X Formation Name: Text label for the X battle formation.
 * -- V Formation Name: Text label for the V battle formation.
 * -- Hide When Disabled: Main menu option is only availaible if your party has 5 members. When set to true, battle formation
 * option won't be shown on the main menu when unavailaible. If false, the option will be disabled but still visible.
 * -- Allow Param Changes: Allow actors base param changes according to formation. Set it to false if you just wanna use battle
 * formation for visual purposes
 *
 * --------------------------------------------------------
 * --------------------------------------------------------
 * ABOUT STATS' CHANGES
 * --------------------------------------------------------
 * --------------------------------------------------------
 *
 * When changing battle formation, actors' stats will also change during battle. Changes will be random and only affect
 * class's base params. Changes are calculated according the following criteria:
 * - Line formation: no changes
 * - X Formation: random values between 0 and 10%. No changes for Actor1. Actors 2 and 3 have increased atk, mat and agi,
 * but reduced def, mdf and luk. Viceversa for actors 4 and 5.
 * - V Formation: random values between 0 and 5%. No changes for Actors 2 and 3. Actor 1 has increased atk, mat and agi,
 * but reduced def, mdf and luk. Viceversa for actors 4 and 5.
 *
 * This is just the option i opted for. Feel free to change it to your own taste.
 *
 *
 * --------------------------------------------------------
 * --------------------------------------------------------
 * TERMS OF USE
 * --------------------------------------------------------
 * --------------------------------------------------------
 *
 * You must credit me if you are using this plugin
 * You can use this plugin for non-commercial projects.
 * You can use this plugin for commercial projects.
 *
