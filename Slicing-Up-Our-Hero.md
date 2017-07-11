### Previous > [[Creating a Platform]]

## Same old, same old

Now that we've got our background and our first platform, let's get our hero setup! In the `Project` view again, let's go back to our `Sprites` folder and find the `spelunky` spritesheet. Again, we'll need to change its `Sprite Mode` to `Multiple` and then open up the `Sprite Editor`. 


## Slicing by cell size

The difference this time, however, is in how we're slicing. If we allow Unity to slice the sprites into their smallest sizes, then when we animate the sprites together, they will be different shapes and it will look wrong. So instead, when we open up the `Slice` menu, change the `Type` to `Grid By Cell Size`. This will allow us to cut this spritesheet up into images of the same size. 

With the new options that pop below where we selected, let's change `Pixel Size` to `X: 80, Y: 80` to create an 80x80 image. This is just the right size to split our boxes evenly with this specific spritesheet. 

![Hero slice ](http://i.imgur.com/sl8agQT.png)

After closing that menu, you should be able to notice those very faint lines surrounding the different sprites of our hero. You can see that they cut up our spritesheet just like we want it to. Click `Apply` and close out of the `Sprite Editor`. 

## Placing the hero

Our `spelunky` spritesheet is ready to go! So let's start with the idle state. Drag the `spelunky_0` icon to the scene view right above the platform. Mine is set right on top of my platform at `X: -6, Y: -3.5, Z: 0`.

We also want to make sure to set our Hero's [Sorting Layer](https://github.com/dnorth/Unity_2D_Introduction/wiki/Creating-a-Platform#sorting-layers) to `Player`. 

![Placing the hero](http://i.imgur.com/yqH2IjC.png)

### Next > [[Setting up Hero Collisions]]