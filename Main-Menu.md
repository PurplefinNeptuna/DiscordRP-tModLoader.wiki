You can also override the main menu status, but because there can be only one status, for now, image assets for the main menu can only be added to my Discord App.

### How to add your own image asset
1. Icon or image asset for your mod (minimal size 512x512)
2. your preferred image asset key (recommended using "mod_" prefix)
3. DM me on [Discord](https://discordapp.com/users/193785327343632384/) your image and the desired key

### Menu Override Mod Call
<table>
    <thead>
        <tr>
            <th>Alias</th>
            <th>Parameter</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
			<td rowspan=6><code>"MainMenu"</code><br><code>"MainMenuOverride"</code></td>
			<td><code>string detail</code></td>
			<td>Text for first line</td>
        </tr>
		<tr>
			<td><code>string addDetail</code></td>
			<td>Text for second line</td>
		</tr>
		<tr>
			<td><code>string largeImageKey</code></td>
			<td>Discord App's image asset key for large image</td>
		</tr>
		<tr>
			<td><code>string largeImageText</code></td>
			<td>Large image tooltip</td>
		</tr>
		<tr>
			<td><code>string smallImageKey</code></td>
			<td>Discord App's image asset key for small image<br>(optional)</td>
		</tr>
		<tr>
			<td><code>string smallImageText</code></td>
			<td>Small image tooltip<br>(optional)</td>
		</tr>
    </tbody>
</table>