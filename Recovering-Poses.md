The following instructions will help you to start recovering poses.

# Recovering Poses

To start recovering poses, follow these steps:
1. Select an image
2. Select the corresponding object model
3. Rotate the object model to a similar position as visible in the image
4. Click on the image on a characteristic point of the object (you can also start with the 3D model and then click on the image)
5. Click the same point on the 3D model - the program will show the number of click points at the bottom left
6. Repeat setps 4 - 5 until at least *6* correspondences were created - more correspondences help to make the pose more accurate
7. Click the "Recover" button at the bottom of the pose editor
8. You should see the recovered pose on the image (if not then the algorithm might have computed incorrect rotation and translation, try to alter the translation values until you see the model or start over again)
9. To refine the pose, select it from the list or click the object with the respective mouse button (right click by default, can be set in the settings)
10. After pose refinement, don't forget to press "Save"

![Imgur](https://i.imgur.com/lwsKfn3.png)

You can always abort the creation process from the edit menu.

# Adjusting the view

The program allows to adjust the zoom distance using the zoom slider (the one with the magnifying glass) and to adjust transparency of the rendered objects using the transparency slider (the one with the 3D box next to it). Here is the program with different transparency settings (checkout the PoseViewer in the lower left corner):

Opaque | Semi Transparent | Transparent
--- | --- | ---
![Imgur](https://i.imgur.com/XBqtWnt.png) | ![Imgur](https://i.imgur.com/1L6OIxD.png) | ![Imgur](https://i.imgur.com/OFzXN90.png)

If you have segmentation masks for your images (some datasets provide them without 3D annotations) you can also set the corresponding path in the settings and flip the switch at the bottom to show the segmentation mask instead of the actual image. Click on the cross-hair to reset the position of the image you are currently viewing.
