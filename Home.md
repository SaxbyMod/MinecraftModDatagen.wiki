# Minecraft Mod Datagen

This is a application which intends to do datagen for the user without the hassle of figuring out how to implement data gen into the mod.

## How do I use it?

1. Download the latest release version of the application.
2. Open and Extract the Zip.
3. RUN `MinecraftModDatagen.exe`.
4. Tell it the versioning system as of writing theres only a Release system.
5. Input the sought after minecraft version, at the moment there is only 1.21.4
6. Fill out the CSV that has been created in the executable folder for each item you want to generate, If the item has multiple model textures or item textures split it with a `;` Also do not use spaces in the rows to seperate the columns as its split specifically by comma.
7. Wait for generation to complete.
8. Once its complete check Datagen/[Version] for the datagened files.

## How to enter info by Model Type;

### 1.21.4

#### How to Enter into the CSV

All models will be in the following format `ModID, EntryName, ModelType, ModelTextureName, ItemTextureName`

| Item | What It Is |
|:-:|:-:|
| ModID | This is the mods ID, and is what is utilized to make the directory's in the output |
| EntryName | This is the internal name for the item for example `planks` would be the internal name for oak planks |
| ModelType | This is the way to set the type of Model that you are trying to create |
| ModelTextureName | This is essentially what sets the Model's Texture's if the model type has multiple than it needs to be split up by `;` symbols without spaces |
| ItemTextureName | This is optional but it is what sets the Item Texture for the newly added model or item. |

#### Cube_All

Enter into the CSV something like `chisel_unlimited,bismuth_block,Cube_All,bismuth_block,` Optionally the last part can be filled for a texture for the item rather than a model.

#### Cube

Enter into the CSV something like `chisel_unlimited,bismuth_block,Cube,D;U;N;E;S;W,`

Model Texture Name is defined as;

| Symbol | Definition |
|:-:|:-:|
| D | The texture that shows on the bottom face of the Cube |
| U | The texture that shows on the top face of the Cube |
| N | The texture that shows on the front face of the Cube |
| E | The texture that shows on the left face of the Cube |
| S | The texture that shows on the back face of the Cube |
| D | The texture that shows on the right face of the Cube |

Optionally the last part can be filled for a texture for the item rather than a model.

#### Button

Enter into the CSV something like `chisel_unlimited,bismuth_button,Button,bismuth_block,` Optionally the last part can be filled for a texture for the item rather than a model.

#### Slab

Enter into the CSV Something like `chisel_unlimited,bismuth_slab,Slab,1;2;3;4;5;6;7;8;9;10;11;12,`

Model Texture Name is defined as;

| Symbol | Definition |
|:-:|:-:|
| 1 | Slab Bottom; Bottom |
| 2 | Slab Bottom; Side |
| 3 | Slab Bottom; Top |
| 4 | Slab Double; Down |
| 5 | Slab Double; Up |
| 6 | Slab Double; North |
| 7 | Slab Double; East |
| 8 | Slab Double; South |
| 9 | Slab Double; Down |
| 10 | Slab Top; Bottom |
| 11 | Slab Top; Side |
| 12 | Slab Top; Top |

For 4-9 the system utilizes Cube_All's Datagen to make the Double Slab variant, so that there's more customizability available.

Optionally the last part can be filled for a texture for the item rather than a model.
