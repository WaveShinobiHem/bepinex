# Bepinex - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://waveshinobihem.github.io/bepinex/)
## Introduction

Bepinex is a modding framework designed to enhance and expand the capabilities of Unity-based games on Windows. It allows users to install and manage various mods, enabling customization, additional features, and improved gameplay experiences. This framework addresses the challenge of integrating mods seamlessly without compromising game stability.

With Bepinex, users can easily install plugins, modify game behaviors, and access a range of community-created content. This not only enriches the gaming experience but also allows developers to test and implement new features quickly. Users can expect a straightforward setup process and a robust plugin architecture tailored for Unity games.

Bepinex serves as a bridge between the game engine and the user, providing a structured way to interact with and modify game code. Whether you are a casual gamer looking to tweak a few elements or a developer aiming to create complex modifications, Bepinex provides the tools necessary to realize your vision.

---

## System Requirements

| Requirement        | Details                                       |
|-------------------|-----------------------------------------------|
| Operating System   | Windows 10 and Windows 11                    |
| Architecture       | x64 (64-bit)                                 |

### Additional Requirements

- **Processor**: A multi-core processor is recommended for optimal performance, especially when running multiple mods.
- **RAM**: At least 4 GB of RAM is recommended, although 8 GB or more is preferred for a smoother experience, particularly with more demanding games.
- **Disk Space**: Sufficient disk space is required to accommodate the Bepinex framework and any additional mods you choose to install. Depending on the number of mods, this may range from a few megabytes to several gigabytes.

---

## Features

- **Mod Management**: Bepinex provides a centralized system for managing mods, allowing users to easily install, enable, or disable different plugins with minimal effort. This eliminates the need for manual file manipulation, making the process more user-friendly.

- **Plugin Architecture**: The plugin system is designed to be flexible, enabling developers to create and distribute custom content, which enhances the game's functionality. With a straightforward API, developers can add new features or modify existing ones.

- **Community Support**: A vibrant community supports Bepinex, providing a wealth of plugins and mods. Users can find and share downloads, tips, and troubleshooting advice through forums and social media channels dedicated to Bepinex.

- **Compatibility with Unity Games**: Specifically tailored for Unity, Bepinex ensures that mods function correctly with compatible games, minimizing conflicts and maximizing performance. This focus allows Bepinex to optimize methods of hooking into game code.

- **Easy Installation Process**: The installation of Bepinex is user-friendly, with clear instructions guiding users through the setup. Users are encouraged to follow step-by-step instructions to ensure a smooth start, easing the entry barrier for newcomers.

- **Console Logging**: Bepinex features a console log that helps users and developers troubleshoot issues, providing real-time feedback and error messages during gameplay. This feature is invaluable for both mod developers and users experiencing problems.

- **Custom Configuration**: Users can customize settings through configuration files, allowing for tailored gameplay experiences and mod management preferences. This ensures that users can adjust mod settings to suit their playstyle.

- **Performance Monitoring**: Bepinex includes features for monitoring the performance of installed mods, helping users identify any that may cause slowdowns or crashes. This proactive approach aids in maintaining a stable gaming experience.

- **Frequent Updates**: The framework is regularly updated to support new games and modifications, ensuring users have access to the latest features and enhancements. Keeping the framework current helps maintain compatibility with the newest Unity releases.

- **User-Friendly Documentation**: Comprehensive documentation is available, guiding users through installation, usage, and troubleshooting, making it easier to utilize the full potential of Bepinex. This resource is essential for both beginners and advanced users.

---

## How It Works

1. **Installation**: Begin by downloading Bepinex from a trusted source. Extract the files into your Unity game's directory, following the instructions provided in the README file included in the package to install it into your Unity game directory. The location of the game directory is typically where the game's executable file resides.

2. **Mod Installation**: Once Bepinex is installed, you can download compatible mods or plugins. Place these files in the designated Bepinex plugins folder to enable them in your game. The plugins folder is typically located at `BepInEx/plugins`. Ensure that the mods you download are compatible with your version of Bepinex and the respective game.

3. **Configuration**: Customize the settings for your installed mods by editing the configuration files as needed. These files are usually found in the `BepInEx/config` folder and allow users to modify parameters that dictate how the mods behave within the game. This customization can lead to a more enjoyable and personalized gameplay experience.

4. **Launch and Play**: Start your game as usual. Bepinex will automatically load the installed mods, enhancing the gameplay experience with the new features and options. If any issues arise, consult the console log for diagnostics.

### Example of a Typical Workflow

Imagine you're playing a Unity game that you enjoy but feel could benefit from additional features. Here's a simplified workflow using Bepinex:

- **Step 1**: Download and extract Bepinex to your game directory.
- **Step 2**: Search for a mod that adds new weapons to the game.
- **Step 3**: Download the mod and place it in the `BepInEx/plugins` folder.
- **Step 4**: Open the configuration file for the mod and adjust the settings according to your preferences (e.g., enable/disable certain weapon types).
- **Step 5**: Launch the game and enjoy your enhanced experience with new weapons available.

---

## Compatibility

**Operating Systems and Architecture**  
Bepinex is compatible with Windows 10 and Windows 11, specifically for x64 systems. Users on these platforms can expect seamless integration with Unity-based games.

**Hardware Requirements**  
While minimum hardware specifications are not explicitly defined, users should have a reasonably modern system capable of running Unity games effectively. A multi-core processor and adequate RAM will significantly enhance performance.

**Runtime Dependencies**  
Bepinex does not specify any additional runtime dependencies in the available documentation. Users are encouraged to ensure their Unity games are up-to-date for optimal compatibility. This can include ensuring that graphics drivers and the .NET framework are current.

**Limitations and Notes**  
While Bepinex is designed for Unity games, not all Unity games are supported. Users should check compatibility with specific games before installation to avoid issues. Some games may have anti-cheat mechanisms in place that could interfere with modding capabilities. Always check community forums or the Bepinex compatibility list for insight on specific titles.

---

## FAQ

### What is Bepinex used for?

Bepinex is a modding framework specifically designed for Unity-based games. It allows users to install and manage various mods, enhancing their gaming experience by adding new features, customizing gameplay, and improving overall functionality.

### How do I install Bepinex?

To install Bepinex, download the framework from a reliable source. Extract the files into your Unity game's directory, following the included README instructions. This simple process will set up Bepinex for managing mods and plugins.

### Can I use Bepinex on any Unity game?

Bepinex is tailored for Unity games, but compatibility varies. Not all Unity games support Bepinex, so it is essential to check specific game compatibility before installation to ensure a smooth experience.

### What should I do if I encounter issues with mods?

If you experience issues with mods while using Bepinex, check the console log for error messages that can help identify the problem. Also, ensure that all mods are compatible with your version of Bepinex and the game itself. If necessary, disable all mods and re-enable them one by one to isolate the issue.

### How can I remove Bepinex from my system?

To remove Bepinex, simply delete the Bepinex files and folders from your Unity game directory. Ensure that you also remove any mods or plugins you installed to avoid leftover files that may affect future installations. If you run into issues after removal, consider verifying the game files through the game client (e.g., Steam) to restore any original components.

---

## Disclaimer

Details regarding Bepinex can vary by version and system configuration. Users are advised to back up important data before making significant changes to their gaming environment to prevent data loss. Use mods at your own risk, as they can sometimes lead to unstable game behavior, especially if they conflict with each other or the base game.

---

## License

The exact license for Bepinex is not specified in the available documentation. Users should consult the license distributed with the software for specific terms and conditions regarding usage and redistribution. Typically, modding frameworks like Bepinex operate under permissive licenses, but confirming this is essential for compliance.
