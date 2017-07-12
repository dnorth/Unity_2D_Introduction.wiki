### Previous > [[Setting Up Hero Collisions]]

## Test it out
Now that our hero can collide with objects, let's hit the `Play`button to see what happens! 

![Falling](https://media.giphy.com/media/BfDVOpvaXySas/giphy.gif)

UH OH! Gravity is affecting our hero and he's trying to collide with something but he just FELL THROUGH THE GROUND! It was fast, so stop the game and press play again so you can see it happening. 

The problem here is that even though our hero is trying to collide with things, our platform is only just an image! It has no way to detect if something is colliding with it. We're going to have to beef up our platform if we want our hero to be on top of it. 

## Platform Collision

Select your `platform_0` Game Object by either clicking on it in the `Hierarchy` or double clicking on it in the `Scene` view. In the `Inspector` view let's click `Add Component` and search for a `Box Collider 2D` component to add. 
  * ⚠ You might be tempted to add a regular `Box Collider` component. Please note that that is the 3D counterpart and we won't be needing it in this tutorial.  
  
To create a nice effect, where it looks like the hero is standing in the grass of the platform and not just directly on top of it, let's make this box collider a little bit smaller. I set my `Offset -> X: 0, Y: 0` and `Size -> X: 7.1, Y: 0.65`. 

![Box Collider Platform](http://i.imgur.com/zFd0a8Z.png)

_*NOW*_ let's press `Play` and see what happens.

Our hero stays right where he is supposed to, on top of the platform! 

And now he's ready to get some movement commands. For this, we're going to have to make a new Script and dive into some C# code. 

### Next > [[Horizontal Movement]]