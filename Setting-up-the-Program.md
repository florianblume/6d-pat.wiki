## Starting the program

After successfully starting the program, you should be presented with an initial view like the following, just without any paths:

![The 6D-PAT UI](https://i.imgur.com/KNeVfOY.png "The 6D-PAT UI")

## Setting up the data paths

Perfect, now open the settings dialog by clicking "Settings" on top. This view should open up (without the paths):

![The 6D-PAT settings dialog](https://i.imgur.com/fHqxbIM.png "The 6D-PAT settings dialog")

Select the folder, where your images reside. The program can load `png` and `jpg/jpeg` files. It is important that the folder containing the images also contains a file called `info.json`, which holds the camera matrix for each individual image. The format of the file as to comply to the following:

```
{
        "image_file_name": {
                                "K": [f_x, 0.0, c_x, 0.0, f_y, c_y, 0.0, 0.0, 1.0]
                           }
}
```

The `image_file_name` is the filename without the full path but including extension, e.g. `0000.jpg`. If you do not have such a file (also in a different format) and you don't know how to create one, please be referred to the (*FlowerPower Neural Network* repository)[https://github.com/Sonnentierchen/flowerpower_nn], which provides a Python function in its utility folder that can create a default camera info file. Be aware, that to recover the poses the real camera matrices should be used.

If you have segmentation images corresponding to your images you can select the respective folder. Leave it like it is otherwise. The program will only load the segmentation images, if their number matches the number of images. If the loading of segmentation images worked correctly, you will be able to switch to viewing it after selecting an image and clicking the toggle at the bottom of the pose viewer (see image further below). This allows you to see misaligned poses better.

Now, also set the path to the object models that you want to use to recover poses. The program is able to load all 3D formats supported by Assimp.

If you do not have a poses file yet, create an empty JSON file and select it in the settings view under "Poses path".

Depending on the dataset you have, the program should now look a bit like this:

![6D-PAT with loaded images](https://i.imgur.com/dfCrgwa.png "6D-PAT with loaded images")

Click on an image and afterwards on an object model. The program should look like this (of course without the boxes):

![6D-PAT with annotations](https://i.imgur.com/MyHoIhT.png "6D-PAT with annotations")

The images in object models in the picture are from the (T-Less dataset)[http://cmp.felk.cvut.cz/t-less/]. A script to convert the T-Less camera matrix format and ground-truth poses format to the one expected by the program can be found in the utility folder of the FlowerPower repository.

The components marked in the picture are the following ones:

**A**: The currently selected path to load images from.
**B**: The gallery showing the loaded images.
**C**: The pose viewer that is able to display a selected image, as well as renders any annoated poses.
**D**: The currently selected path to load object models from.
**E**: The gallery showing the loaded object models.
**F**: The pose editor that is able to display selected object models, which can be rotated using the mouse and moved around using the arrow keys, and allows editing exisiting poses and to recover new ones.