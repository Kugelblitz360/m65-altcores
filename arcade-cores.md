# Arcade Machine Cores

- URL: https://kugelblitz360.github.io/m65-altcores/arcade-cores.html
- Published: 2024-07-22T11:31:07.484Z
- Updated: 2026-12-16T22:02:07.828Z
- Description: The MEGA65 can also be turned into an arcade game machine. As many early arcade games rely on fast reaction times, an FPGA-based recreation is…
- Author: Boris Schneider-Johne

The MEGA65 can also be turned into an arcade game machine. As many early arcade games rely on fast reaction times, an FPGA-based recreation is much more faithful than software emulation. Unfortunately, arcade games usually require a complete FPGA slot for a single game.

## Important Details about Arcade Games

To recreate the game two parts are needed: An FPGA Core and image files for the ROMs. The Core is like a Core for a home computer and only has the “hardware” part of the machine. It still requires the actual software, which is a seperate file, even if the Core can only play one specific game. Arcade Game ROMs are available in many flavours on internet, but the Core usually requires a very specific format. You need to read the instructions per Core very carefully and follow them to the letter to create the correct files. This in some cases requires *Python* on your computer. Due to copyright and licensing reasons, there is no official archive where Cores and ROMs are bundled ready to use.

Some Arcade Machine Cores support “DIP Switches”. This refers to the switches on the arcade board itself and these are shown on screen. **Do not open the MEGA65 to change the DIP switches inside.**

| Game | Link | Comments |
|---|---|---|
| [1942](https://en.wikipedia.org/wiki/1942_(video_game)) | [Github](https://github.com/sho3string/1942_MEGA65_r3_r6) |  |
| [1943](https://en.wikipedia.org/wiki/1943:_The_Battle_of_Midway) | [Github](https://github.com/sho3string/1943_MEGA65_r3_r6) |  |
| [Bank Panic](https://en.wikipedia.org/wiki/Bank_Panic) | [Github](https://github.com/sho3string/BankPanicMEGA65_R3_R6) |  |
| [Black Tiger](https://en.wikipedia.org/wiki/Black_Tiger_(video_game)) | [Github](https://github.com/sho3string/BlackTiger_MEGA65_r3_r6) |  |
| [Bosconian](https://en.wikipedia.org/wiki/Bosconian) | [Github](https://github.com/sho3string/BosconianMEGA65_r3_r6) |  |
| [Bomb Jack](https://en.wikipedia.org/wiki/Bomb_Jack) | [Github](https://github.com/sho3string/BombjackMEGA65) |  |
| [Bump'n'Jump](https://en.wikipedia.org/wiki/Bump_%27n%27_Jump) | [Github](https://github.com/sho3string/BurninRubberMEGA65_R3_R6) | also known as "Burnin' Rubber" |
| [Commando](https://en.wikipedia.org/wiki/Commando_(video_game)) | [Github](https://github.com/sho3string/Commando_MEGA65_r3_r6) |  |
| [Dig Dug](https://en.wikipedia.org/wiki/Dig_Dug) | [Github](https://github.com/sho3string/DigDugMEGA65_R3_R6) |  |
| [Double Dragon](https://en.wikipedia.org/wiki/Double_Dragon_(video_game)) | [Github](https://github.com/sho3string/DoubleDragon_MEGA65_r3_r6) |  |
| [Elevator Action](https://en.wikipedia.org/wiki/Elevator_Action) | [Github](https://github.com/sho3string/ElevatorAction_MEGA65_R3_R6) |  |
| [Exciting Hour](https://en.wikipedia.org/wiki/Mat_Mania) | [Github](https://github.com/sho3string/ExcitingHour_MEGA65_r3_r6) | Internationally known as Mat Mania  |
| [Exed Exes](https://en.wikipedia.org/wiki/Savage_Bees) | [Github](https://github.com/sho3string/ExedExes_MEGA65_r3_r6) |  |
| [Galaga](https://en.wikipedia.org/wiki/Galaga) | [Github](https://github.com/sho3string/GalagaMEGA65_r3_r6) |  |
| [Gaplus](https://en.wikipedia.org/wiki/Gaplus) | [Github](https://github.com/sho3string/GaplusMEGA65_R3_R6) |  |
| [Galaxian](https://en.wikipedia.org/wiki/Galaxian) | [Github](https://github.com/sho3string/GalaxianMEGA65_r3_r6) |  |
| [Ghosts'n Goblins](https://en.wikipedia.org/wiki/Ghosts_'n_Goblins_(video_game)) | [Github](https://github.com/sho3string/GnGMEGA65) | R3 only, ported to R6 [here](https://github.com/rjaremczak/gng_mega65_r6) |
| [Gunsmoke](https://en.wikipedia.org/wiki/Gun.Smoke) | [Github](https://github.com/sho3string/Gunsmoke_MEGA65_r3_r6) |  |
| [Gyruss](https://en.wikipedia.org/wiki/Gyruss) | [Github](https://github.com/sho3string/GyrussMEGA65_R3_R6) |  |
| [Mr. Do!](https://en.wikipedia.org/wiki/Mr._Do!) | [Github](https://github.com/sho3string/MrDO_MEGA65_r3_r6) |  |
| [Operation Wolf](https://en.wikipedia.org/wiki/Operation_Wolf) | [Github](https://github.com/sho3string/OperationWolf_MEGA65_r3_r6) | Supports 1351 and Amiga mice |
| [Out Run](https://en.wikipedia.org/wiki/Out_Run) | [Github](https://github.com/sho3string/Outrun_MEGA65_r3_r6) | Supports paddles (Atari and Commdore) |
| [Pac-Land](https://en.wikipedia.org/wiki/Pac-Land) | [Github](https://github.com/sho3string/Pacland_MEGA65_r3_r6) |  |
| [Psycho-Nics Oscar](https://en.wikipedia.org/wiki/Psycho-Nics_Oscar) | [Github](https://github.com/sho3string/PsychoNicsOscar_MEGA65_r3_r6) |  |
| [Rastan Saga](https://en.wikipedia.org/wiki/Rastan_Saga) | [Github](https://github.com/sho3string/Rastan_MEGA65_r3_r6) |  |
| [Rush'n Attack](https://en.wikipedia.org/wiki/Rush%27n_Attack) | [Github](https://github.com/sho3string/RushnAttackMEGA65_r3_r6) | also known as "Green Beret" |
| [Sega System 1](https://www.system16.com/hardware.php?id=693) | [Github](https://github.com/sho3string/SEGASYS1MEGA65_r3) | Choplifter, Pitfall II, Up'n'down, Wonderboy, Wonderboy in Monsterland |
| [Space Invaders](https://en.wikipedia.org/wiki/Space_Invaders) | [Filehost](https://files.mega65.org?id=86e35b07-d472-4b85-ad22-fbf9762df294) |  |
| [Stargate](https://en.wikipedia.org/wiki/Stargate_(1981_video_game)) | [Github](https://github.com/sho3string/StargateMEGA65_R3_R6) |  |
| [Terra Force](https://en.wikipedia.org/wiki/Terra_Force) | [Github](https://github.com/sho3string/TerraForce_MEGA65_r3_r6) |  |
| [Time Pilot](https://en.wikipedia.org/wiki/Time_Pilot) | [Filehost](https://files.mega65.org?id=062663a5-5e3b-453c-930b-d650bb49fe93) | Follow the instructions in the ZIP file |
| [Time Pilot '84](https://en.wikipedia.org/wiki/Time_Pilot_%2784) | [Github](https://github.com/sho3string/TimePilot84_MEGA65_r3_r6) |  |
| [Xevious](https://en.wikipedia.org/wiki/Xevious) | [Github](https://github.com/sho3string/XeviousMEGA65) | R3 only, ported to R6 [here](https://github.com/rjaremczak/xevious_mega65_r6) |
