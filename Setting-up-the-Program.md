## Starting the program

After successfully starting the program, you should be presented with an initial view like the following, just without any paths:

![The 6D-PAT UI](https://imgur.com/2OUp3iV.png "The 6D-PAT UI")

## The data loaders

You can choose between
* the standard JSON data loader which expects a certain format
* and providing a Python script that loads the data and provides it to the program in a certain format

Open up the settings and select Load & Save:

![The 6D-PAT settings dialog](https://imgur.com/oTcxsuK.png "The 6D-PAT settings dialog")

### JSON data loader

#### Camera info file

The JSON data loader expects a `info.json` _in_ the images folder, so like this

```
images_dir
    0001.jpg
    0002.jpg
    ...
    info.json
```

 It has to conform to the following format:

```
{
    "image_filename.jpg/png": {
        "K": [fx, 0, cx, 0, fy, cy, 0, 0, 1]
    }
}
```

where `fx`, `fy`, `cx`, `cy` are the usual camera parameters.

##### Setting near and far plane

If you need custom near and far planes (default to 50 and 2000, respectively), e.g. when you have really small or really large 3D models, you can either set the near and far plane for all images in the `info.json` file by defining `nearPlane` and `farPlane` as floats on the root level (same level as the image entries), or you define `nearPlane` and `farPlane` for an image individually. If you have set near and far plane on the root level they will be used in case that an image doesn't define custom values. If you don't define them, they default to 50 and 2000.

In case that you are using the Python Script to load data, you can return the near and far plane in the dict. Otherwise the same default values as above will be used.

#### Ground truth file (i.e. the file where you store the poses to)

The JSON data loader expects the ground truth file to be in JSON format:

```
{
    "image_filename.jpg/png": {
        "R": [r11, r12, r13, r21, r22, r23, r31, r32, r33],
        "t": [t1, t2, t3],
        "id": pose_id,
        "obj": obj_model_filename.obj/fbx/...
    }
}
```

Right now I'm not sure about the rotation matrix but that should be the order. Try out some other order if it doesn't work.

### Python data loader

_Hint:_ Checkout the example T-Less loader in the `src/scripts` folder to see what's expected.

_Hint 2:_ If your script can't find certain packages try to add them using `sys.path.append`. On my system the wrong interpreter was used (Ubuntu's default and not my Anaconda), so I simply installed python again using `apt-get install pyhon3` which did the trick for importing packages like `yaml`. Just try to append the paths to the packages or let me know if you have any other idea.

---

**Note:** You have to take care of errors in your script, otherwise the program won't load properly.

---

The Python data loader expects your Python script to have these functions:

`load_images(images_path, segmentation_images_path)` is expected to return a list of (Python) dicts which look like this:

```
{
"img_id": Either the int index or some custom ID you give your images (only for poses to identify them)
"img_path": "image_filename_0000.jpg/png"
"base_path": "path/to/folder/where/image/is/in"
"K": [fx, 0, cx, 0, fy, cy, 0, 0, 1]
}
```

You can also return `nearPlane` and `farPlane` for each image. If you don't, they default to 50 and 2000. In case that you have really small or really large images it might be necessary to set the near and far plane to smaller or larger values, respectively.

`load_object_models(object_models_path)` is expected to return a list of (Python) dicts which look like this:

```
{
"obj_id": Either the int index or some custom ID you give your object models (only for poses to identify them)
"obj_model_path": "object_model.[any extension Assimp supports (.obj, .fbx, ...)"
"base_path": "path/to/folder/where/object_model/is/in"
}
```

`load_poses(path)` is expected to return a list of lists of (Python) dicts (list of images, for each image a list of poses):

```
{
"img_id": Either the int index or some custom ID you give your object models (only for poses to identify them)
"obj_id": Either the int index or some custom ID you give your object models (only for poses to identify them)
"R": The rotation of the pose
"t": The translation of the pose
}
```

The program will try to find the corresponding image and object model, i.e. make sure the IDs are correct or else no poses will be loaded.

`persist_pose(path, pose_id, image_id, image_path, obj_id, obj_path, rotation, translation, remove)` is supposed to persist the given pose and remove it if remove is `true`. It is expected to return `true`, if everything went alright.


## Setting up the data paths

Perfect, now open the settings dialog by clicking "Settings" on top. This view should open up (without the paths):

![The 6D-PAT settings dialog](https://imgur.com/bUegKfQ.png "The 6D-PAT settings dialog")

Select the folder, where your images reside. The program can load `png` and `jpg/jpeg` files. 

### The images path

#### Normal images

The program will load all files from the image path and pick out only the image files. Depending on the type of data loader you chose (the default JSON loader or the Python script loader), you need to provide the camera info file in the respective format.

#### Segmentation images

If you have segmentation images corresponding to your images you can select the respective folder. The program will check whether the number of normal images and segmentation images match, and if so match them by sorting them before (i.e. make sure they use the same naming scheme). If loading the segmentation images was successful, you can view them in the pose viewer (the lower right part of the program), by clicking the switch - which is only clickable if a segmentation is present.

### The object models path

This is the path that is used to load the object models from. Supported file formats are all formats supported by Assimp (used internally by Qt3D).

### The poses file

Now, also set the path to the object models that you want to use to recover poses. Choose an empty file if you want to start empty. If you want to load existing poses you have to conform either to the specific JSON format of the default JSON loader or provide the data through a Python script.

## Having everything ready

Depending on the dataset you have, the program should now look a bit like this:

![6D-PAT with loaded images](https://imgur.com/RVV9fKf.png "6D-PAT with loaded images")

You can now continue with the [steps to recover a pose](https://github.com/florianblume/6d-pat/wiki/Recovering-Poses)!

Disclaimer: Object models and images are from the [T-Less dataset](http://cmp.felk.cvut.cz/t-less/).