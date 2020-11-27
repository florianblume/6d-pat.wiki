The following instructions will help you to start recovering poses.

# Recovering Poses

To start recovering poses, follow these steps:
1. Select an image
2. Select the corresponding object model
3. Rotate the object model to a similar position as visible in the image
4. Click on the image on a characteristic point of the object
5. Click the same point on the 3D model - the program will show the number of click points at the bottom left
6. Repeat setps 4 - 5 until at least *6* correspondences were created - more correspondences help to make the pose more accurate
7. Click the "Create" button at the bottom of the pose editor
8. You should see the recovered pose on the image
9. To refine the pose, select it from the drop down and edit it using the controls
10. After pose refinement, don't forget to press "Save"

![The pose recover process](https://i.imgur.com/JiQqxwv.png "The pose recover process")

You can always abort the creation process from the edit menu. You can also remove poses using the "Remove" button and adjust the transparency of the objects on the image using the slider labled "Transparency". This allows you to see the image behind overlapping object models. The "Copy" button allows to copy poses from another image and the "Duplicate" button allows to duplicate poses.

# Hurray! You're good to go and can now annotate millions of images!

**Some more screenshots of the program:**

The program showing the T-Less ground-truth poses:
![The program showing the T-Less ground-truth poses](https://i.imgur.com/U7UuETx.png "The program showing the T-Less ground-truth poses")

The program showing the corresponding segmentation mask, which were rendered manually beforehand using the ground-truth files of T-Less. The toggle is highlighted with the green rectangle:
![TThe program showing the corresponding segmentation mask, which were rendered manually beforehand using the ground-truth files of T-Less](https://i.imgur.com/lWNDisG.png "The program showing the corresponding segmentation mask, which were rendered manually beforehand using the ground-truth files of T-Less. The toggle is highlighted with the green rectangle.")