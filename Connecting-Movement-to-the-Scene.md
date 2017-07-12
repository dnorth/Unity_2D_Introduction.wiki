### Previous > [[Horizontal Movement]]

## Adding the Script to the Hero
Now that we've scripted the user being able to move horizontally, let's go back to the Unity Editor and use our new script! (Make sure to save before moving though) 

In the `Project` view, click on your `MovementController` script and drag it to the `spelunky_0` Game Object in the `Hierarchy` view.     * Alternatively, if you select the `spelunky_0` Game Object beforehand, then you can drag your `MovementController` script to the `Inspector` view

If everything is correct up until this point (meaning you don't have any errors indicated by red text in the bottom left of the editor) then you should be able to select your `spelunky_0` Game Object and see the new `Movement Controller (Script)` component in your inspector. 
  * Take note of the `Speed Factor` parameter that is editable in the editor. It shows the default `5` but can be changed to any number to make your hero move faster or slower as you please!

![Connecting Script](some-image)

## Progress and Problems

Let's click `Play` again and see if our hero can move now! 

![Moving left and right](moving-gif)

HUZZAH! He moves! But play around with it for a little bit and you'll notice a few things... 

1. He only faces one direction, so if you move him backwards he doesn't flip around
2. He stands still while moving, he's moving but not walking!
3. You can't jump (that's expected since we only got the horizontal input)

To fix number `1`, let's hop back into the movement script. We can have him flip around by editing the transform of the sprite. We will apply a negative scale to the X (horizontal) axis and it will flip the character for us.

### Next > [[Facing Both Ways]] 