### Previous > [[Setting up the Background]]

## Platform Setup

Now that we have a background, we're going to want to add some kind of platform for our hero to stand on. Let's go back to the `Sprites` folder in the `Project` view and click on the `platform` sprite. 

Unlike the `background`, we can't just drag and drop the `platform` sprite wholesale. You'll notice that there are actually multiple platforms in this image and we want to break them apart. 

With the `platform` image selected, go to the `Inspector` tab and update the `Sprite Mode` property on this sprite. The default is single, meaning Unity assumes this sprite is a single image. Since we know it's not, let's update the mode to `Multiple` so that Unity knows that we want to separate this sprite into multiple sprites.

![Platform Setup](http://i.imgur.com/3sAZwgx.png)

## Slice it up!

Find the `Sprite Editor` button in that same `Inspector` view and click on it. 
  * If you get a message about Unapplied import settings, go ahead and click Apply

A new `Sprite Editor` window should pop up with an enlarged version of your sprite. On the top left, there should be a dropdown menu called `Slice` that we will click. This menu will help us slice our sprite into multiple sprites with a helpful tool.

Once the `Slice` menu is open, you'll notice a few settings. For the platforms, these default settings are fine. Go ahead and click `Slice` at the bottom of the window. Unity will automatically find the borders of the images for us, and create a box that will surround each supposed sprite individually.

Each platform should now have its own box around it, and it's _REALLY_ hard to see, but if you look closely you'll notice it's there.

![Slicing Platforms](http://i.imgur.com/4dGKu0W.png)

## Placing the Platform

Exit the menu. Once you're done being marveled at this awesome tool, click `Apply` (Top right corner) and then close the `Sprite Editor`. 

Now if you look in the `Project` view, you should see your single sprite and if you click on the arrow pointing to the right of the platform sprite, you'll see it is composed of 5 sub-sprites. 
   * &#x2757; Tip: If your images aren't being shown or are too small, try sliding the slider at the bottom right corner of the `Project` view to the right to make them grow

Let's take the biggest platform, `platform_0` and add that to our scene. You can place it anywhere you think is good, but if you want a reference point, mine is starting at `X: -4, Y: -4, Z: 0`. You can change it to this position by clicking on the Game Object in the `Scene` or `Hierarchy` view. Now looking at the `Inspector` tab, change the `Transform -> Position` component to match the numbers given. 

![Platform Scene View](http://i.imgur.com/l97mr9y.png)

## Scene camera view vs. Game camera view

You'll notice that part of the platform is inside the white-outlined camera boundaries and part of it is outside. Hit the `Play` button to see what this translates to once it loads in the game view.

You can see that the camera boundaries translate directly. In the game view, part of the platform is shown, and part of it is not. So if you place your platform on your own, just make sure that you place part of it _SOMEWHERE_ within the camera boundaries. 

![Platform Game View](http://i.imgur.com/bzeJ9xg.png)

### Next >  [[Slicing Up Our Hero]]