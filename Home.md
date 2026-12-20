# Aetheris PBR · Player guide

**Iris Edition 1.3** for Minecraft Java Edition

[Get Aetheris PBR on Modrinth](https://modrinth.com/shader/aetheris-pbr) · [Report a bug](https://github.com/berrabahismail2003-cloud/Aetheris-PBR-Support/issues)

## Install with Iris

1. Launch Minecraft Java with Iris and Sodium versions that match your game version.
2. Open **Video Settings → Shader Packs → Open Shader Pack Folder**. This opens the folder for the instance you are playing.
3. Put `Aetheris-PBR-Iris-v1.3.zip` in that folder. Leave it zipped.
4. Return to **Shader Packs**, select Aetheris PBR and choose **Apply**.
5. Open **Shader Pack Settings** and start with **Balanced**.

The default Minecraft textures work. If you use a LabPBR 1.3 resource pack, enable it under **Resource Packs**. If materials look wrong, try turning off **Materials and water → LabPBR 1.3**.

## Choose a profile

| Profile | Shadow distance | Water reflections | Cloud steps |
| --- | ---: | --- | ---: |
| Fast | 80 blocks | Sky only | 8 |
| Balanced | 112 blocks | 16 reflection steps | 20 |
| Ultra | 160 blocks | 32 reflection steps | 28 |

For a fair comparison, stand at the same spot by a river and wait for the chunks to load. If the frame rate drops, reduce **Cloud steps**, then **Reflection steps**, then **Shadow distance**.

## Adjust the picture

| What you see | Where to look | What to try |
| --- | --- | --- |
| Leaves shimmer or moving objects leave trails | Camera and color | Turn **Temporal anti-aliasing** off and **Stable edge smoothing** on. Temporal anti-aliasing overrides edge smoothing. |
| Lava looks too bright | End and Nether | Lower **Lava brightness** from 0.85 to 0.65. This also affects the Overworld. |
| The End looks too dark | End and Nether | Raise **End brightness** from 1.0 to 1.2. |
| Clouds cover too much sky | Sky and fog | Lower **Cloud coverage** from 0.55 to 0.45. |
| Sunlight on water looks too strong | Materials and water | Reduce **Sun on water** from 0.65. **Wave strength** controls the ripples separately. |
| Bright blocks have a strong halo | Camera and color | Reduce **Bloom strength**. |

## If the screen goes black

Disable the shader to check that the world displays normally. Then try **Balanced** with **Auto exposure** off under **Camera and color**. If the pack fails to load, look for the first shader error in `logs/latest.log` in your game instance folder.

## Report a bug

[Search existing issues](https://github.com/berrabahismail2003-cloud/Aetheris-PBR-Support/issues) first. If the problem is new, [open a report](https://github.com/berrabahismail2003-cloud/Aetheris-PBR-Support/issues/new) with the following details.

- What you expected, what happened and how to reproduce it
- Minecraft, Iris, Sodium and Aetheris versions
- Graphics card, driver version and operating system
- Dimension, profile, resource packs and any settings you changed
- A screenshot or the first shader error and program name, if available

Reports are public. Remove usernames, private paths, server addresses and any other personal details before posting. A short error excerpt is enough. Please keep shader files and ZIP archives out of reports.