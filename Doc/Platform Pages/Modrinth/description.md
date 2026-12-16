<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <img src="https://img.shields.io/badge/Requires-MCA_Reborn_%26_Wildfire-teal?style=for-the-badge" alt="Requires MCA Reborn and Wildfire">
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library_(26.3)-purple?style=for-the-badge&logo=modrinth" alt="Requires Dasik Library on 26.3"></a>
  <img src="https://img.shields.io/badge/Environment-Client_%26_Server-success?style=for-the-badge" alt="Client and Server">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.2%20|%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 26.2 and 26.3">
</p>

# MCA Female Gender Bridge

> **"Visual rendering and genetics bridge connecting MCA Reborn villagers with Wildfire's Female Gender Mod."**

Running **MCA Reborn** alongside **Wildfire's Female Gender Mod** causes duplicate or conflicting chest rendering on extended player models while leaving MCA villagers using MCA's flat legacy chest geometry.

**MCA Female Gender Bridge** suppresses duplicate MCA player chest layers (`PlayerEntityExtendedModelMixin`), hides MCA's built-in villager chest box (`VillagerEntityBaseModelMCAMixin`), attaches a standalone `McaBreastRenderLayer` mapped to each villager's active skin texture and MCA genetics (`scale = 0.7 + breastSize * 0.5`), and provides spring-lerp motion physics (`McaBreastPhysicsEngine`) and genetic inheritance helpers (`GeneticsBridge`).

Part of the **Delayed Gratification Collection** — deep entity, simulation, and ecosystem mods.

> [!NOTE]
> **1 Jar 1 Version Policy & Dependencies:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (`26.2`, `26.3`). Download the exact build matching your Minecraft version.
> - **Required Dependencies:** Requires **[Fabric API](https://modrinth.com/mod/fabric-api)**, **MCA Reborn (`>=8.0.0`)**, and **Wildfire's Female Gender Mod** (`com.wildfire.main.WildfireGender` checked at startup via `ModVersionGuard`). On **MC `26.3`**, **[Dasik Library](https://modrinth.com/mod/dasik-library)** (`>=1.9.0`) is also required.

---

## Features

### Conflict-Free Player & Villager Model Bridging
- **Suppresses Duplicate Player Meshes:** `PlayerEntityExtendedModelMixin` hides MCA's `breasts` and `breastsWear` parts during `setupAnim`, `copyVisibility`, and `setAllVisible` so Wildfire renders player anatomy cleanly without overlapping geometry.
- **Replaces Legacy Villager Chest Geometry:** `VillagerEntityBaseModelMCAMixin` hides MCA's flat `breasts` part on villagers while `VillagerLikeEntityMCARendererMixin` attaches `McaBreastRenderLayer`.

### Genetics-Scaled Villager Rendering (`McaBreastRenderLayer` & `McaBreastModelBox`)
- Resolves each adult female villager's active custom or indexed MCA skin (`skins/skin/<gender>/<index>.png`) automatically.
- Scales the `McaBreastModelBox` dynamically from `VillagerVisuals.breastSize()` (`0.7f + breastSize * 0.5f`), skipping babies, non-female villagers, and zero-size values cleanly.
- Includes `GeneticsBridge.calculateInheritedBreastGene` (daughter trait sampling within `[0.0, 1.0]` with bounded `±0.075` mutation variance) and `McaBreastPhysicsEngine` state tracking.

---

## Compatibility & Supported Anchors

| Dimension | Status |
| :--- | :--- |
| **Required Companion Mods** | MCA Reborn (`>=8.0.0`) & Wildfire's Female Gender Mod |
| **MC `26.2`** | Supported (`1.3.1+26.2`, Fabric Loader `>=0.16.0`) |
| **MC `26.3`** | Supported (`1.3.1+26.3`, Fabric Loader `>=0.19.5`, Dasik Library `>=1.9.0`) |

---

## Install Instructions

1. Install Fabric Loader, **[Fabric API](https://modrinth.com/mod/fabric-api)**, **MCA Reborn** (`>=8.0.0`), and **Wildfire's Female Gender Mod** (plus **[Dasik Library](https://modrinth.com/mod/dasik-library)** on MC `26.3`).
2. Place the **MCA Female Gender Bridge** JAR matching your Minecraft version inside `mods/`.
3. Launch Minecraft — villager rendering and player model deduplication activate automatically with no configuration required.

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Role | Author / Link |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Delayed Gratification Collection |
| **License** | [Dasik Source-on-Request License (DSRL v1.0)](https://rifaditya.github.io/DSRL/license.html) |
| **Source & Issues** | [GitHub Repository](https://github.com/Rifaditya/DG-MCA-Female-Gender-Bridge) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/mca-female-gender-bridge/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Delayed Gratification Collection</em><br>
  <em>Description last updated: December 16, 2026</em>
</p>