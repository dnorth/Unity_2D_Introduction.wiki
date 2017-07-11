### Previous > [[Slicing Up Our Hero]]

## Introducing the Rigidbody2D

Since we want our hero to move, we'll need to add some kind of movement component to him! The way we'll do this in this tutorial is by adding a `Rigidbody2D` component to him. This will allow him to be acted on by physics forces (like gravity). 
  * &#x2757; Tip: There are many ways to make a sprite move. While the forward motion won't be utilizing the Rigidbody, our jump will be

We'll do this by making sure we have our `spelunky_0` Game Object selected, and in the `Inspector` view, clicking `Add Component` at the bottom. Then we'll search for `Rigidbody2D` and clicking on the `Rigidbody 2D` component that shows up.
  * &#x26a0; You might be tempted to add a regular `Rigidbody` component. Please note that that is the 3D counterpart and we won't be needing it in this tutorial.  

![Rigidbody2D](http://i.imgur.com/v37ucg3.png)

## Freezing Rotation

This adds a new component to our Game Object with a lot of different options. We're not going to worry about most of those except for the `Contraints` option. Open that menu up and where it says `Freeze Rotation` we're going to select the `Z` box. This will make sure we can't do any funny rotations because we don't want him flipping when he gets to the edge of the platform (For silliness you can leave this unchecked and see what happens when you move slowly towards the edge of the platform. But this won't work until we've got platform collision setup).

![Freeze Rotation](http://i.imgur.com/xiO3sZB.png)

## Introducing the BoxCollider2D

Next we'll want to add another component. Click `Add Component` and search for the `Box Collider 2D` component. This will let our hero collide with objects. 
  * &#x26a0; You might be tempted to add a regular `Box Collider` component. Please note that that is the 3D counterpart and we won't be needing it in this tutorial.  

![Box Collider](http://i.imgur.com/d3arAUd.png)

## Editing the Box Collider

You'll notice a green box form around our hero. Any other collider that touches this box will be counted as a collision with our hero. This box seems too big for our hero! So let's make it a bit smaller.

On the `Box Collider 2D` object in the `Inspector` view, click the button by `Edit Collider`. In your `Scene` view, you'll notice that the green box surrounding your hero now has a few little green `Handles` you can grab and move. This will allow you to manually edit the collision box to just the right size. You can also set it in the options. Mine is set to `Offset -> X: 0, Y: 0` and `Size -> X: 0.45, Y: 0.52`. 

![Box Collider 2D](http://i.imgur.com/uuQT6aL.png)

### Next > [[Setting Up Platform Collisions]]