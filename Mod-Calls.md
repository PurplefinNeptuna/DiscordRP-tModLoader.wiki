This mod currently supports adding your own Discord App for your own mod Rich Presence.  
**It's recommended to use mod.Call in `PostSetupContent`.**
## Add New Discord App ID to DiscordRP
Before DiscordRP can detect your content, you should have your own Discord App for your mod.
### Requirements
1. [Discord App](https://discord.com/developers/applications) for the Rich Presence.
2. Add Images to your Discord app assets named `atk_magic`, `atk_melee`, `atk_range`, `atk_summon`, `atk_throw` using this [images](https://github.com/PurplefinNeptuna/DiscordRP-tModLoader/tree/master/AssetImage) or using your own custom image.

## Available Mod.Call Commands
All parameters are required unless stated otherwise.
<table>
    <thead>
        <tr>
            <th>Command</th>
            <th>Alias</th>
            <th>Parameter</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2>Add Discord App ID<br><b>(required)</b></td>
            <td rowspan=2><code>"AddClient"</code><br><code>"AddNewClient"</code><br><code>"NewClient"</code><br><code>"AddDiscordClient"</code></td>
            <td><code>string ID</code></td>
            <td>Discord App Client ID</td>
        </tr>
        <tr>
            <td><code>string key</code></td>
            <td>Unique name for the ID  (<b>key</b>)</td>
        </tr>
        <tr>
            <td rowspan=5>Add New Boss</td>
			<td rowspan=5><code>"AddBoss"</code></td>
			<td><code>List&lt;int&gt; npcIDs</code><br>or<br><code>int npcID</code></td>
			<td>List of NPC ID for the boss</td>
        </tr>
		<tr>
			<td><code>string name</code></td>
			<td>Boss name</td>
		</tr>
		<tr>
			<td><code>string imageKey</code></td>
			<td>Discord App's image asset key</td>
		</tr>
		<tr>
			<td><code>float priority=16f</code></td>
			<td>Boss priority</td>
		</tr>
		<tr>
			<td><code>string clientKey="default"</code></td>
			<td>Key from AddClient command</td>
		</tr>
        <tr>
            <td rowspan=5>Add New Biome/Event</td>
			<td rowspan=5><code>"AddBiome"</code><br><code>"AddEvent"</code></td>
			<td><code>Func&lt;bool&gt; checker</code></td>
			<td>Checker function for biome/event, must return true to be detected</td>
        </tr>
		<tr>
			<td><code>string name</code></td>
			<td>Biome/event name</td>
		</tr>
		<tr>
			<td><code>string imageKey</code></td>
			<td>Discord App's image asset key</td>
		</tr>
		<tr>
			<td><code>float priority</code></td>
			<td>Biome/event priority</td>
		</tr>
		<tr>
			<td><code>string clientKey="default"</code></td>
			<td>Key from AddClient command</td>
		</tr>
    </tbody>
</table>