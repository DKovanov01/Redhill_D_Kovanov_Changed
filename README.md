# Redhill_D_Kovanov

## Setup
**Requirements**
- Unreal Engine 5.6.1
- Microsoft Visual Studio 2022 C++ Build Tools (MSVC v143, Windows SDK, and required .NET SDK)
- Git
- Git LFS

**Recommended IDE**
- JetBrains Rider 2025.3.3 (used during development)
- Visual Studio 2022 is also supported.

**Setup Instructions**
1. Download and install Git if it isn't already installed.
2. Download and install Git LFS.
   Once installed, open Git Bash or Command Prompt and run "git lfs install" to initialize Git LFS to your account.
4. Open Git Bash or Command Prompt and navigate to the directory where you'd like to store the project.
   Run "git clone https://github.com/DKovanov01/Redhill_D_Kovanov_Changed.git" to download the project.
6. Navigate into the cloned project directory and ensure all tracked assets have been downloaded with the command "git lfs pull".
7. Open "Redhill_D_Kovanov.uproject" using Unreal Engine 5.6.1.
8. Allow Unreal Engine to rebuild the project modules if prompted.
   If compilation fails, close the Unreal Editor, right-click "Redhill_D_Kovanov.uproject" and select Generate Visual Studio project files.
   Open the generated solution in your preferred IDE, select "Development Editor" configuration and "Win64" platform.
   Build Redhill_D_KovanovEditor target.
   Once compilation succeeds, run "Redhill_D_Kovanov.uproject" again.

Note: Downloading the repo as a ZIP is not recommended, as git LFS files may not be retrieved properly.

**Gameplay Instructions**
- Movement: "W", "A", "S", "D";
- Jump: "Space";
- Interaction Key: "E";
- Reset Key: "F";
- Close Game: "Esc";

To complete the game, reach the lever on the right side of the room, interact with it to open the door, and leave the room;
