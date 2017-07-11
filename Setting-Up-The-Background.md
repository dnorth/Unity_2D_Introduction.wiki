### Previous > [[Getting Started]]

## Getting the workspace setup

Let's start off by looking at the `Sprites` folder. We have a few sample sprites to use and for the project we'll only be using the `background`, `platform`, and `spelunky` sprites but the others are provided for convenience if you wanted to enhance the project. 
  * When you click on a sprite and look at the `Inspector` tab, you'll notice that the `Pixels Per Unit` has been changed to 128. The default is 100 and there is no problem with either, but I prefer to change my `Pixels Per Unit` to powers of 2. 
  
By default, the `Game` tab might be the main tab selected, but while we're working on the project let's make sure the `Scene` tab is being shown for us. 

## Placing the background

The first item we'll want for our platformer is a background. This is as easy as dragging the `background` sprite to the `Hierarchy` tab, which will create a new Game Object called `background` and you can see in the `Inspector` tab that this has a few components. Notably, a `Transform` and a `Sprite Renderer`. 
  * Every Game Object in Unity has a Transform, and the rest of the components are optional!
  
You should see the background image in your Scene view. Take notice of the scene view and the white-outlined box with a camera logo in the middle. This is what your camera will see when you start your game. Since we want our background to be _BIGGER_ than our camera view, we'll have to manipulate this image. 

![Placing the background](http://i.imgur.com/3l5Lcsy.png)

## Scaling the background

With the `background` image selected in the `Hierarchy` view, look over to the `Inspector` tab and change the `Scale` of the image. You can test out different values that work for you, but I changed my scale to `X: 3, Y: 1.5, Z: 1` and it is now sufficiently large enough to cover the camera boundaries.

If you click anywhere in the `Scene` view and then scroll out, you can see the entire object that is the same image you had before, but scaled to a larger size.

![Scaling the background](http://i.imgur.com/FkuVFIV.png)

### Next > [[Creating a Platform]]