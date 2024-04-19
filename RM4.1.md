# Importing Blender models in ReMapper

⚠️ Before you start this, make sure you have already have:
- [ReMapper installed](https://github.com/Swifter1243/ReMapper/wiki/Installing-ReMapper)
- [ReMapper setup for your map](https://github.com/Swifter1243/ReMapper/wiki/Setting-Maps-Up)
- [ReMapper Blender Exporter installed in Blender](https://github.com/Swifter1243/ReMapper-Blender-Exporter)

If you have all of these done, you can continue!

## Exporting Models from Blender

First thing you should do when opening Blender is save your .blend file in your map folder.

<img src="https://github.com/Nasafrasa/MapScripts/assets/86539501/0d84c208-a576-4ac3-885b-591174fb7719" width="400">

You can name the .blend file anything you want, it doesn't matter.

Then you can start modelling anything you want in Blender! Just make sure to only use cubes, as ReMapper can **not** import the mesh of objects.

<img src="https://github.com/Nasafrasa/MapScripts/assets/86539501/cae4a082-fe03-4e89-bb3a-3ab9e70d989e" width="400">
<img src="https://github.com/Nasafrasa/MapScripts/assets/86539501/9ad708fb-3247-4094-96f2-82ca55841d45" width="400">

Next after we model something we like and want to import it into Beat Saber, we can export it using the [ReMapper Blender Exporter Addon](https://github.com/Swifter1243/ReMapper-Blender-Exporter) we should've installed earlier.

<img src="https://github.com/Nasafrasa/MapScripts/assets/86539501/c55fbd07-bd92-45fa-92ea-15e55487396f" width="700">

- `Show Object Color` - i forgor, not important right now.
- `File Name` - Name of the model that we will reference in our code, I'm going to be calling this model "skrunkle"
- `Only Selected` - Only exports the objects selected in Blender. For example if I had this on, the model would only export the one cube I have selected above instead of all of the cubes.
- `Export Animations` - Exports animations we made in Blender. I don't have this on since I am only making a static environment, this skrunkle is NOT moving.
- `Sample Rate` - Basically how accurately the Blender animation should be exported. The lower the number, the more accurate the animation is, but the more events there are too. We don't need to worry about this number for this example, so I just have it set at 1.
- `Export` - Exports the model to the same place as the .blend file, thats why we saved the .blend file in our map folder!

## Using the Model in Code

Alright now we can open our code:
```ts
import * as rm from "https://deno.land/x/remapper@4.0.0/src/mod.ts"

const map = await rm.readDifficulty("ExpertPlusLawless", "ExpertPlusStandard");

// ----------- { SCRIPT } -----------


// Example: Run code on every note!

// map.notes.forEach(note => {
//     console.log(note.time)
// })


// ----------- { OUTPUT } -----------

map.save();
```
We then can make some lines of code that will make our environment:
```ts
import * as rm from "https://deno.land/x/remapper@4.0.0/src/mod.ts"

const map = await rm.readDifficulty("ExpertPlusLawless", "ExpertPlusStandard");

// ----------- { SCRIPT } -----------


// Make a new variable called scene, which is a new ModelScene that is made up of cube geometry
const scene = new rm.ModelScene(rm.geometry("Cube"))
// Make a static scene using the model we exported in Blender, "skrunkle"
scene.static("skrunkle");


// ----------- { OUTPUT } -----------

map.require("Chroma"); // Make sure chroma is enabled!
map.save();
```
Then after we run the code and look in Beat Saber, we should see that the model is now in the game!

<img src="https://github.com/Nasafrasa/MapScripts/assets/86539501/aa689ba0-d808-4456-b292-e59c32eed593" width="400">
