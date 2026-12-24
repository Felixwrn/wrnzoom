WRNzoom `1.0-SNAPSHOT` compatibility release for the Minecraft 26.4 Fabric client and Java 25. This is a client mod, not a Bukkit/Paper server plugin.

Download `untitled1-1.0-SNAPSHOT.jar` and place it in the client's `mods` folder. Install Fabric Loader >=0.20.0 and the Fabric API build that matches your Minecraft version (>=0.169.4+26.4). `SHA256SUMS` contains the checksum of this exact release build.

This build loads on Minecraft 26.4 and its patch releases such as 26.4.1. Minecraft 26.3 refuses it; keep using the `mc26.3` release there.

The zoom key uses Minecraft's SDL-compatible C-key mapping. A smoke check against the Minecraft 26.4 and 26.4.1 runtime classes verified the key identity and pressed/released state. The release workflow performs a clean Gradle build before uploading the final runtime JAR; source JARs are excluded. This repository has no automated test sources. The visible FOV change and graphical in-game behavior were not tested.
