**dev branch**   

Execution of this is VERY expensive as I have to reconstruct the mapping between the original vertices and the ones on your model which could not match if you modified the model in blender by joining something.  
It will take some minutes, and you will not be able to edit the scene or use Unity while this operation is running. It's not crashing it just takes a long time and scales horribly with the amount of vertices your mesh has. (I think its exponential. Sorry)

## Importing a Blendshape | Users
You should have a .bst file

Now go to your top bar in Unity and click `VRCAssetAdd` then `Blendshape Transfer`.  
Drag and drop the mesh from your scene that you want to add the blendshape to, usually indicated by the creator of the bst file, and click `Import`. This will open a window that will allow you to pick the bst file, open it and you're done! :D

## Exporting a Blendshape | Creators
Go to your top bar in Unity and click `VRCAssetAdd` then `Blendshape Transfer`.  
Drag and drop the mesh from your scene to the `Export Blendshape > Mesh` menu, select the Blendshape you want to export from the dropdown menu and click Export, name it how you want and save! :D

## How do I check what scale my model is
Click on the Mesh you want to check the scale for (not the parent object, you need to click the one with a Mesh Renderer)

![Imgur](https://i.imgur.com/YiwLhDp.png)

And then check the scale:

![Imgur](https://i.imgur.com/3HWjTbq.png)
