# OneClient Android (Full Game-Launching Build)

Built on top of **Zalith Launcher 2** (`GPL-3.0`), bundling real Minecraft: Java Edition launching, OpenJDK 8/17/21/25, LWJGL 2/3, Modrinth & CurseForge mod/modpack installer, live draggable Control Editor, and universal Sodium-compatible renderers (**MobileGlues**, **Freedreno/Turnip**, **KopperZink**, **NGGL4ES**, **GL4ES**, **Panfrost**, **VirGL**).

## Customizations Added for OneClient
- **Rebranded** as `OneClient` (`1C`) with custom violet cube adaptive icon and dark obsidian splash screen (`#0E1019`).
- **OneClient Dark Violet Theme** enabled by default (`DarkMode.Enable`, custom seed `#8B5CF6`).
- **Universal Sodium Default Renderer**: defaults to **`MobileGlues`** (`acaf8100-bbaf-4d68-b30d-38bf42fcd640`), which runs modern Sodium/Iris on **Mali, MediaTek, Exynos, PowerVR, and Adreno**. *(Snapdragon/Adreno users can switch to `Freedreno/Turnip` in Settings → Renderer for maximum raw FPS.)*
- **Boot-Safe Resolution & Performance**: defaults to **80%** resolution scale + **Sustained Performance Mode** enabled.
- **Tuned RAM Auto-Allocation** (`SettingsInitializer.kt`): scales cleanly up to `2048 MB` (6 GB), `2816 MB` (8 GB), `3584 MB` (12 GB), and `4608 MB` (12 GB+) instead of capping at `2048 MB`.
- **Dedicated `OneCfg` Button** (`GLFW_KEY_RIGHT_SHIFT`) added to `default_layout.json` to open the original **OneConfig** in-game UI in one tap (while keeping full drag/resize/rebind editing).
- **Lean CI Matrix**: builds `arm64` and `arm` APKs covering modern and older Android phones.

## Quick Start on Android
1. Install the `arm64` APK (modern phones) or `arm` APK (32-bit phones).
2. Add an account (Offline works immediately; for Microsoft OAuth in your own fork, add `OAUTH_CLIENT_ID` as a GitHub Actions secret from an Azure App Registration).
3. Open **Download → Modpacks → Modrinth** → search **`OneClient`** → install directly (or import a `.mrpack` file). **OneConfig**, HUD, and OG in-game UI stay completely untouched.
4. Launch the game! Use **`OneCfg`** to open OneConfig and enable the virtual mouse/cursor anytime.

## Credits & License
- Upstream runtime & UI: **Zalith Launcher 2** by MovTery and contributors (GNU GPL v3.0)
- Universal GLES 3.2 Sodium bridge: **MobileGlues**
- Original Minecraft Android runtime architecture: **PojavLauncher** / **Amethyst**
