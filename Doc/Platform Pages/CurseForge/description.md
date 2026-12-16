<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <img src="https://img.shields.io/badge/Requires-MCA_Reborn_%26_Wildfire-teal?style=for-the-badge" alt="Requires MCA Reborn and Wildfire">
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library_(26.3)-purple?style=for-the-badge&amp;logo=modrinth" alt="Requires Dasik Library on 26.3"></a>
  <img src="https://img.shields.io/badge/Environment-Client_%26_Server-success?style=for-the-badge" alt="Client and Server">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.2%20|%2026.3-brightgreen?style=for-the-badge" alt="Minecraft 26.2 and 26.3">
</p>
<h2>MCA Female Gender Bridge</h2>
<blockquote><p><strong>"Visual rendering and genetics bridge connecting MCA Reborn villagers with Wildfire's Female Gender Mod."</strong></p></blockquote>
<p>Running <strong>MCA Reborn</strong> alongside <strong>Wildfire's Female Gender Mod</strong> causes duplicate or conflicting chest rendering on extended player models while leaving MCA villagers using MCA's flat legacy chest geometry.</p>
<p><strong>MCA Female Gender Bridge</strong> suppresses duplicate MCA player chest layers (<code>PlayerEntityExtendedModelMixin</code>), hides MCA's built-in villager chest box (<code>VillagerEntityBaseModelMCAMixin</code>), attaches a standalone <code>McaBreastRenderLayer</code> mapped to each villager's active skin texture and MCA genetics (<code>scale = 0.7 + breastSize * 0.5</code>), and provides spring-lerp motion physics (<code>McaBreastPhysicsEngine</code>) and genetic inheritance helpers (<code>GeneticsBridge</code>).</p>
<p>Part of the <strong>Delayed Gratification Collection</strong> — deep entity, simulation, and ecosystem mods.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Dependencies:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (<code>26.2</code>, <code>26.3</code>). Download the exact build matching your Minecraft version. - <strong>Required Dependencies:</strong> Requires <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong>, <strong>MCA Reborn (<code>>=8.0.0</code>)</strong>, and <strong>Wildfire's Female Gender Mod</strong> (<code>com.wildfire.main.WildfireGender</code> checked at startup via <code>ModVersionGuard</code>). On <strong>MC <code>26.3</code></strong>, <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong> (<code>>=1.9.0</code>) is also required.</p></blockquote>
<hr>
<h2>Features</h2>
<h3>Conflict-Free Player &amp; Villager Model Bridging</h3>
<ul>
  <li><strong>Suppresses Duplicate Player Meshes:</strong> <code>PlayerEntityExtendedModelMixin</code> hides MCA's <code>breasts</code> and <code>breastsWear</code> parts during <code>setupAnim</code>, <code>copyVisibility</code>, and <code>setAllVisible</code> so Wildfire renders player anatomy cleanly without overlapping geometry.</li>
  <li><strong>Replaces Legacy Villager Chest Geometry:</strong> <code>VillagerEntityBaseModelMCAMixin</code> hides MCA's flat <code>breasts</code> part on villagers while <code>VillagerLikeEntityMCARendererMixin</code> attaches <code>McaBreastRenderLayer</code>.</li>
</ul>
<h3>Genetics-Scaled Villager Rendering (<code>McaBreastRenderLayer</code> &amp; <code>McaBreastModelBox</code>)</h3>
<ul>
  <li>Resolves each adult female villager's active custom or indexed MCA skin (<code>skins/skin/<gender>/<index>.png</code>) automatically.</li>
  <li>Scales the <code>McaBreastModelBox</code> dynamically from <code>VillagerVisuals.breastSize()</code> (<code>0.7f + breastSize * 0.5f</code>), skipping babies, non-female villagers, and zero-size values cleanly.</li>
  <li>Includes <code>GeneticsBridge.calculateInheritedBreastGene</code> (daughter trait sampling within <code>[0.0, 1.0]</code> with bounded <code>±0.075</code> mutation variance) and <code>McaBreastPhysicsEngine</code> state tracking.</li>
</ul>
<hr>
<h2>Compatibility &amp; Supported Anchors</h2>
<table>
  <thead>
    <tr>
      <th>Dimension</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Required Companion Mods</strong></td>
      <td>MCA Reborn (<code>>=8.0.0</code>) &amp; Wildfire's Female Gender Mod</td>
    </tr>
    <tr>
      <td><strong>MC <code>26.2</code></strong></td>
      <td>Supported (<code>1.3.1+26.2</code>, Fabric Loader <code>>=0.16.0</code>)</td>
    </tr>
    <tr>
      <td><strong>MC <code>26.3</code></strong></td>
      <td>Supported (<code>1.3.1+26.3</code>, Fabric Loader <code>>=0.19.5</code>, Dasik Library <code>>=1.9.0</code>)</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Install Instructions</h2>
<ol>
  <li>Install Fabric Loader, <strong><a href="https://modrinth.com/mod/fabric-api">Fabric API</a></strong>, <strong>MCA Reborn</strong> (<code>>=8.0.0</code>), and <strong>Wildfire's Female Gender Mod</strong> (plus <strong><a href="https://modrinth.com/mod/dasik-library">Dasik Library</a></strong> on MC <code>26.3</code>).</li>
  <li>Place the <strong>MCA Female Gender Bridge</strong> JAR matching your Minecraft version inside <code>mods/</code>.</li>
  <li>Launch Minecraft — villager rendering and player model deduplication activate automatically with no configuration required.</li>
</ol>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Role</th>
      <th>Author / Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Delayed Gratification Collection</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">Dasik Source-on-Request License (DSRL v1.0)</a></td>
    </tr>
    <tr>
      <td><strong>Source &amp; Issues</strong></td>
      <td><a href="https://github.com/Rifaditya/DG-MCA-Female-Gender-Bridge">GitHub Repository</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/mca-female-gender-bridge/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Delayed Gratification Collection</em><br>
  <em>Description last updated: December 16, 2026</em>
</p>