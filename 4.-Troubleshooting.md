###  I cannot click in the image to complete a correspondence point!

Check the settings which mouse buttons are set for adding correspondence points. On the 3D model, every mouse button is accepted. But on the image, you have to set the mouse buttons to your liking, since you can also move the image plane and selected 3D models, which demands a separate button for adding correspondences and not any mouse button.

###  I cannot see my 3D model on the image!

You might have to add a custom `nearPlane` and `farPlane` in your `info.json` camera info file. They are set to `50` and `2000`, respectively. Depending on the size of your object, they might be really close to the camera and thus not visible due to frustum culling.

###  I cannot save any poses!

Check in the settings whether you have set a correct `poses.json` (or whatever you want to name your poses file) and selected the right method under `Load & Save` (i.e. Default JSON or Python Script).

### The program constantly crashes!

Well, I did not really write any tests (stupid me...) so there are still a lot of bugs in the program. Try to launch the program from the terminal and check the output (and open an issue if there's some error) or try to choose a new empty poses file. I'm always happy to help when something doesn't work.