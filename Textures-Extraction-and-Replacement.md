<p align="center">
<img width="650" height="400" alt="1" src="https://github.com/user-attachments/assets/12d7a9a5-8670-4e6c-a1c1-10f588a8d068" />
</p>

## Table of Contents 
1. [Setup](#1-Setup)
2. [Extraction](#2-Extraction)
3. [Compilation](#3-Compilation)
4. [Textures Scaler](#4-Textures-Scaler)
5. [Modification](#5-Modification)
6. [Final Result](#6-Final-Result)
7. [Tips](#7-Tips)
***

This wiki page is not strictly related to YAKBM, but I decided to create it for this repository because it fits.
**Everything described below works for Prince of Persia: The Sands of Time, Prince of Persia: Warrior Within, and Prince of Persia: The Two Thrones**.
The process described in this tutorial also works for every `.bf` file from the games mentioned above. Even if it’s a modified `.bf` file, the process is the same. So, for every game in the Sands Trilogy and every `.bf` file - after reading these instructions, you will be able to freely edit all textures in these games. But what is a `.bf` file? In short, it's a file format used by the PoP games to store textures and other assets. The scope of this tutorial covers textures only.

If you have any questions or want to follow progress of our mod, visit our [Discord](https://discord.gg/38gyymtZCb).

# 1. Setup

Assuming you’ve already downloaded Peixoto Injector from this repository, all you need to do now is run `peixoto.bat`.
If you get a popup warning about an unsecure file, ignore it. The program is safe, but your OS marks it as unsafe because it comes from an "unknown" source. Once you run the injector, find Prince of Persia in the list on the left. In this tutorial, we'll focus on Prince of Persia: The Two Thrones (T2T). After selecting T2T, scroll down the window on the right and make sure you have all of the following options checked, as shown below:
* Texture swapping 
* Force lockable textures 
* Force anisotropic texture minification

<p align="center">
<img width="804" height="495" alt="2" src="https://github.com/user-attachments/assets/d3e57204-bd78-42c9-b9c0-6def651859b4" />
</p>

As you can see in the picture, the controls are described there. They are pretty self-explanatory. You can remap them however you like.
Now select the first path from the list - VOKSI. You will see two empty folders, but that's fine. Now we can start the extraction.
Don't forget the controls, especially F11, F12, [, ].

<p align="center">
<img width="240" height="157" alt="3" src="https://github.com/user-attachments/assets/477f933d-4eb7-45b4-89e9-b19664a54dc6" />
</p>

# 2. Extraction
From now on I'll keep it short. The rest of the steps are simple.
We'll focus on the wall pointed by the arrow.

<p align="center">
<img width="804" height="495" alt="4" src="https://github.com/user-attachments/assets/15b38b6a-2652-4423-b287-889266e2eccd" />
</p>

Create a shortcut or run the game through peixoto.
Once you start the game, press F11 (in my case) to see the texture thumbnails. Some of them may look too bright, but ignore that. After extraction, when you open them in any graphic editing app, they will look as they should.


<p align="center">
<img width="1004" height="695" alt="5" src="https://github.com/user-attachments/assets/6d14c6cd-ec8f-4825-ab2a-5f6c4d79580c" />
</p>

As you can see, the injector found 440 textures in this area. Now let's find the texture of the wall we want to modify. Use [ and ] to navigate.
You will notice that each selected texture becomes gray. Now press F12 to dump it.

<p align="center">
<img width="804" height="495" alt="6" src="https://github.com/user-attachments/assets/f0dfea2c-72ec-428a-8b82-e8fefd0da543" />
</p>

Now you should be able to find the texture file in your Dumps folder.

<p align="center">
<img width="458" height="165" alt="7" src="https://github.com/user-attachments/assets/2aa77fb4-0eb4-4fc8-b7e2-cd47d12b1ae6" />
</p>

# 3. Compilation

In order to modify the textures, we need to let peixoto know which texture we want to replace by compiling them.
In peixoto, press "Compile Dumps" button and proceed. The more textures you have, the longer this process will take.

<p align="center">
<img width="332" height="60" alt="8" src="https://github.com/user-attachments/assets/86f3a110-bb25-4565-a305-f5e1a5e39c8c" />
</p>

Now you should be able to find the `dump._dds` file in the Dumps folder. This file stores information about the texture we extracted.
Next, copy all the textures from the Dumps folder and paste them into the Replacements folder.

<p align="center">
<img width="459" height="158" alt="9" src="https://github.com/user-attachments/assets/f614b8a2-1b88-46eb-93cd-128ef78b0676" />
</p>


# 4. Textures Scaler

You can also use peixoto’s built-in upscaler. Once you've completed the previous steps, just press the "Texture scalers" button and adjust the settings to your needs.

<p align="center">
<img width="901" height="380" alt="10" src="https://github.com/user-attachments/assets/1f849471-ad5b-4746-b5f0-573db0bc3845" />
</p>

# 5. Modification

Now, let's modify our texture from Replacements folder. Use GIMP or any other program that supports the `.dds` format.

<p align="center">
<img width="784" height="610" alt="11" src="https://github.com/user-attachments/assets/f3db2904-894e-4fe5-a076-74d427e282b2" />
</p>

Once you finish, save the file.

# 6. Final Result

Here's the result of our modification.

<p align="center">
<img width="784" height="610" alt="12" src="https://github.com/user-attachments/assets/73d8651e-efc4-40b4-81a2-66e4c9a6fc75" />
</p>

To make sure everything is correct, you can navigate through the texture thumbnails again and locate the textures we replaced. You'll notice that the texture on the left is the original, while the texture on the right shows our changes.

<p align="center">
<img width="784" height="610" alt="13" src="https://github.com/user-attachments/assets/4389ada3-49b0-4dea-b44f-d73bd352b301" />
</p>

# 7. Tips
* Peixoto's built-in upscaler sucks. Textures upscaled with it are not much better than the originals. It increases the resolution (and file size), but the visual effect is almost the same. Use external upscalers to improve your textures in the Replacements folder, such as [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN).
* Keep in mind that when you open a texture in a graphic editing app, it may appear upside down (at least in GIMP).
* You can always repeat the extraction and compilation process. The `dump._dds` file will be overwritten every time you run the compilation. However, to do this, keep the previously extracted textures in the Dumps folder - they are required for compilation. If you don't plan to extract and use any new textures, you can delete the other textures in the Dumps folder. They are only needed in the Replacements folder. Just don't delete `dump._dds` - this file must remain in the Dumps folder.
* If you want to paste another image onto the texture, it’s best to first convert it to the `.dds` format.
* Before you save the edited texture, make sure it has only one layer. If there are multiple layers, merge them.
* Keep in mind that the injector only detects the textures available in the current in-game location. If you'd like to dump every texture in the game, you'll need to visit other in-game locations and repeat the dumping process. Doing it manually isn't very convenient, so I recommend using a keyboard macro or something similar. Simple macro: press [ or ], press F12, and repeat.
