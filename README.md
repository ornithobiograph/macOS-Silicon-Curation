# macOS Silicon Curation

![macOS Silicon Curation Steam Store Main Page](https://github.com/ornithobiograph/macOS-Silicon-Curation/blob/main/media/logos/mn.png)


[macOS Silicon Curation](https://store.steampowered.com/curator/46776873-macOS-Silicon-Curation/) is a [Steam Curator](https://partner.steamgames.com/doc/marketing/curators) project that focuses on curating a list of games natively supporting Mac hardware equipped with Apple Silicon family chipset.

### The objectives of the curation project are to:
1. Highlight the best games on Steam that also have native Apple Silicon supports without Rosetta or additional tweaks needed.
2. Inform consumers on which games that are not fully Apple Silicon native, ensuring high quality games that are both x86 & Apple Silicon-compatible are promoted in lieu of Steam Store's lack of proper filtering and/or developers that has abandoned old game projects.
3. Advocating and assisting indie and high end developers on implementing their games to Apple Silicon platform.

## Testing procedures:

While confirming full nativity is the highest standards for verifying full Apple Silicon compatibility. Some games may perform better on newer M4 series chipset hardware but may suffer greatly on older M1 series or A18 Pro MacBook Neo. Therefore full compatibility testing will include:

1. Confirming full nativity via Activity Monitor and ensuring the game is at 64-bit hardware compatibility, and does not require Rosetta 2 translation layer (which will be obsoleted by macOS 28 release).
2. Performing full benchmark on live hardware. Verifying smooth gameplay and if additional graphic tweaks are required on low-end hardware.
3. Additional verification of plug-n-play hardware accessories, such as Steam Controller or DualSense controllers without additional tweaking via Steam control mapping.

## Steam Curation Categories Definition:

- **Recommended**: This game is fully Apple Silicon native.
- **Informational**: This game is currently running through Rosetta 2 Translation Layer (which may become obsolete by macOS 28 releases); Developer stated future macOS release, or has temporarily rescinded macOS version due to technical difficulties.
- **Not Recommended**: The game will not boot on Apple Silicon hardware due to still being stuck in 32-bit OSX version.

## Credits:

The technical overview and performance graphics may be freely shared, provided proper credit is given to each contributors and direct links to the respected reviews within this GitHub repo are included. Steam, Steam Community & Steam Curator Program are trademarks and copyrights of Valve Corporation; the author does not claim ownership of Steam or its software.
