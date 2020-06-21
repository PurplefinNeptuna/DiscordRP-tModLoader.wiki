```cs
Mod drp = ModLoader.GetMod("DiscordRP");
if (drp != null) {
	//doesn't need to add client first
	drp.Call("MainMenu", "With Test Mod", "In Main Menu", "mod_placeholder", "Test Mod");

	//add client, remember the key
	drp.Call("AddClient", "716207249902796810", "angryslimey");

	//must add client first, use the key from add client
	drp.Call("AddBoss", ModContent.NPCType<NPCs.AngrySlimeyCore>(), "Angry Slimey", "boss_placeholder", 16f, "angryslimey");
	//you shouldn't use "default" as client key, use yours
	drp.Call("AddBiome", (Func<bool>)(() => Main.LocalPlayer.Calamity().ZoneSulphur), "Sulphurous Sea", "biome_sulphur", 50f, "default");
}
```