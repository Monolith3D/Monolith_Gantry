<h1 align="center">Monolith Gantry</h1>

<p align="center">A performance-oriented, configurable CoreXY gantry platform.</p>

<p align="center">
  <a href="https://build.monolith3d.xyz/#gantry"><strong>Monolith Builder</strong></a> ·
  <a href="https://github.com/Monolith3D/LDO_Monolith_Gantry_Kits">LDO Milled Kits</a> ·
  <a href="Docs/">Build Guides</a> ·
  <a href="https://github.com/Monolith3D/Toolheads_for_Monolith">Toolheads</a> ·
  <a href="FAQ.md">FAQ</a> ·
  <a href="https://discord.gg/monolith3d">Discord</a>
</p>

<p align="center"><img src="Images/split_view.png" alt="Monolith Gantry split view" width="900"></p>

> [!IMPORTANT]
> **Step-by-step build guides for the printed and sheet metal versions are not yet available.**
>
> **The sheet metal version is more difficult to build than what the average user is used to. Please evaluate the required patience and skill levels before proceeding.**

## Start here

<p align="center">
  <a href="https://build.monolith3d.xyz/#gantry">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Monolith3D/MISC/main/Common_repo_files/monolith-builder-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Monolith3D/MISC/main/Common_repo_files/monolith-builder-light.png">
      <img src="https://raw.githubusercontent.com/Monolith3D/MISC/main/Common_repo_files/monolith-builder-light.png" alt="Get started in Monolith Builder" width="320" height="140">
    </picture>
  </a>
</p>

- **[Official LDO Milled Gantry Kits](https://github.com/Monolith3D/LDO_Monolith_Gantry_Kits)** for CNC-milled kit documentation and files.
- **[Build guides and assembly notes](Docs/)** for current documentation and X-axis assembly notes.
- **[Toolheads for Monolith](https://github.com/Monolith3D/Toolheads_for_Monolith)** for compatible toolheads, belt clamps, and design guidelines.
- **[FAQ](FAQ.md)** for configuration, sourcing, and assembly questions.
- **[UserMods](UserMods/)** for community-maintained additions and compatibility parts.

## Configurations

| Option | Supported |
| --- | --- |
| **Drive** | 2WD, AWD |
| **Belt width** | 6 mm, 9/10 mm |
| **Material** | Printed, Sheet metal, [LDO milled kits](https://github.com/Monolith3D/LDO_Monolith_Gantry_Kits) |

## What's new

- Round bearing seats in the printed XY joints, motorless mounts, rear mounts and double-shear housings
- Simpler printed rear mounts, with counterbored stepper screws and one fewer double-shear housing screw
- VT NP spacers replace the indexing ribs on the printed VT mounts
- Sheet metal V2 mount plates take the standard 40 x 9 mm belt clamp instead of the hybrid Z-belt clips
- Updated printed Z joint NP spacer

## Design goals

- The shortest and simplest belt path possible with AWD compatibility
- The shortest moment arms possible for increased rigidity even when reusing hardware and motion parts
- Double shear steppers and live shaft idlers for higher belt tensions and better reliability
- Good-looking design
- Cheap BOM

## Performance expectations

**2WD:** Due to the 10-15 cm shorter belt path, with stiffer and lighter XY-joints the printer should perform similarly to a 50 mm smaller one equipped with the same X-axis setup.

**AWD:** It doesn't come at the cost of adding 20 cm belt length and idlers, so input shaper scaling can be close to +100% compared to 2WD due to the truly halved effective belt length. But only when no toolhead or frame bottlenecks are limiting its scaling.

**9/10 mm belts:** For the same belt construction and effective length, stiffness in tension scales directly with width. Compared with a 6 mm belt, a 9 mm belt is 50% stiffer and a 10 mm belt is about 67% stiffer. The goal is to keep flex in the gantry, frame and toolhead small compared with belt stretch. The less those parts flex, the closer the gain in nozzle-to-bed stiffness comes to the gain in belt stiffness.

## What's the catch?

- You have to build a well-balanced system: the increased effective belt stiffness with higher-end gantry configurations will amplify toolhead and frame rigidity issues
- Some toolheads are not yet compatible because of the different belt path, see [Toolheads for Monolith](https://github.com/Monolith3D/Toolheads_for_Monolith) for compatible ones
- Z-chain relocation or Z-umbilical is needed on V2
- Trident rear vertical extrusion brackets have to be rotated by 180 degrees or swapped to regular 2020 brackets based on the gantry configuration

## Community and support

If you have questions or want to stay up to date with Monolith, join the Discord server. If you would like to see more of this and other projects in the future, consider supporting Monolith on Patreon.

<p align="center">
  <a href="https://discord.gg/monolith3d"><img src="https://discord.com/api/guilds/1227971059764953230/widget.png?style=banner3" alt="Join the Discord" width="320" height="140"></a>
  <a href="https://www.patreon.com/monolith3d"><img src="https://raw.githubusercontent.com/Monolith3D/MISC/main/Common_repo_files/patreon_short_button_white.png" alt="Support Monolith on Patreon" width="320" height="140"></a>
</p>

## Acknowledgements

See [Acknowledgements.md](Acknowledgements.md).
