### Previous > [[Facing Both Ways]]

## Creating the Animation

Unity has a great built-in feature that will make the sprite sheet animation really easy for us. In the `Project` view, open up the `Sprites` folder, expand our `spelunky` sprite sheet, and `Shift + Click` on `spelunky_0` through `spelunky_8`

![Sprite select](http://i.imgur.com/fYdxJPN.png)

Right click on the selection and click `Create > Animation`. This will create a new Animation file that we'll name `walking` and just to keep things tidy, let's move it over to the `Animations` folder in our Project view. 

![Animation menu](http://i.imgur.com/DDTTHjN.png)

## Idle "Animation"

Since we want our hero to start out in an idle state, we're also going to need to create an Idle animation. In this case, we're going to right click on `spelunky_0` and `Create > Animation` the same way we did above. Let's call this one `idle` and also move it to the `Animations` folder. 
  * ❗Tip: You can also create an actual animation with other sprites if you want a cool idle animation!

![Idle Animation](http://i.imgur.com/FVfYSuw.png)

## Looping!

The way that we have these animations set up, when we use them they will play once and then stop playing. Because we want the player to believe that the hero is constantly walking, we're going to need the animation to loop indefinitely when it's active. To do this, click on your `walking` animation and in the `Inspector` view, check the `Loop Time` box.
  * ❗Tip: since the idle animation is just one frame, there's no need to loop it unless you created your own!

![Loop Time](http://i.imgur.com/9KiAmOe.png)

### Next > [[The Animator Controller]]