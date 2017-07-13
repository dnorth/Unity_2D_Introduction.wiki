### Previous > [[Animating the Walk]]

## A Cool State Machine

In order to make this and other animations function properly in our scene, we need to setup an `Animator Controller` which will control which animation to show based on what state the player is in at the time. 

![Animator Controller](http://i.imgur.com/1ri5Zut.png)

In our `Animations` folder, right click and select `Create > Animator Controller`. Let's name this `Player` and then double click on it. 

A new `Animator` tab should appear that replaces the `Project` view. We need to be able to see both the `Project` view and the `Animator` view at the same time. So go ahead and drag that to be docked at a different part of your Editor window.
  * ❗ Tip: To navigate around the `Animator` window, hit `Alt + Click` or click and hold the third mouse button (usually the mouse wheel click)

![Animator window](https://zippy.gfycat.com/BlankBronzeAidi.gif)

## Transitions

Drag the `idle` animation into the `Animator` view. Your `idle` animation should now have a line connecting to it from the `Entry`. This line is `Layer Default State`. 

This means that when the Animator is started, this animation will be the first animation played and everything will transition from this starting state. 

Now drag the `walking` animation into the Animator. You'll notice that this time no new lines were created. We need to create any new transitions ourselves. 

![transitions](http://i.imgur.com/O8wsmM8.png)

To do that, we'll right click on the `idle` transition and this will create a new line with the arrow facing away from `idle`. The arrow signifies the direction the transition is happening. So in this case, it is saying "there should be a transition **from** `idle` and **to** somewhere else. Click `walking` to make the transition **from** `idle` and **to** `walking`. 

Do the same thing on the `walking` animation. We want an animation **from** `walking` and **to** `idle`. That way when we stop walking, the animation will go back to the `idle` state. Right click on `walking` in the `Animator` view and then click on `idle` to make that transition.

## Creating Parameters 

We need the animation to be triggered when our `MovementController` script detects that the hero is moving. In order to do this, we need to setup some `parameters` that will trigger movement from one animation state to the next. 

In the `Animator` view, click on the very small `+` under the `parameters` tab. Then select `Bool`. Let's call this parameter `playerWalking`. 

![Player walking parameter](http://i.imgur.com/nZZrIXD.png)

## Hooking up the Parameters

Now that we've got a parameter, we can tell animator transitions need to know *when* to transition to and from states.

Click on the transition going **from** `idle` and **to** `walking` (Remember, that's the one with the arrow facing towards `walking`). 

In the `Inspector` view, there is a property called `Conditions`. Click on the small `+` and it will create a new condition for us. `playerWalking` will map to `true`. This means that when `playerWalking` is true (we'll trigger this in our `MovementController` script) then the animator will make the transition **from** `idle` **to** `walking`. 

Since we're in here, let's make a few tweaks to some of the other properties that will help make this feel more like a real 2D platformer. 

In the `Inspector` tab, uncheck the `Has Exit Time` box. This will make it so that when we set `playerWalking` to true, the animation will not need to finish before moving to the next animation state. 
  * ❗ Tip: Not every game will use this. Sometimes you want an animation to finish before moving into the next state (such as when attacking an enemy)

Also, we're going to expand the `Settings` option and change `Transition Duration (s)` from `0.25` to `0`. The transition duration gives us a smooth transition from one animation to another, so it's not jarring. In our case, we want the animation switch to be instant. So it makes sense to set the duration of transition to `0`.

For a sanity check, here's what your transition should look like now.

![transition final state](http://i.imgur.com/CKYZgqO.png)

We need to do something similar for the transition going **from** `walking` **to** `idle`. So click on that transition and click the `+` under the `Conditions` property. This gives us the same `playerWalking` is `true` condition as before, but this time we're going to modify it.

We want the hero to go **from** `walking` **to** `idle` when `playerWalking` is `false`. So click on `true` and set it to `false`. 

We also want to make sure we uncheck `Has Exit Time` and set `Transition Duration (s)` to `0`. 

![transition final from walking to idle](http://i.imgur.com/WgtjW3t.png)

## Finish up this Long Section!

Man that was a long section! We only have one final thing to do. We need the hero to use this animator controller. We do this the same way we've done it before... drag the `Player` animator onto your player (in the scene, hierarchy view or inspector!)

Now we're ready to enhance our script to use this animator. 

![connecting the animator](http://i.imgur.com/j8LYZHW.png)

### Next > [[Scripting the Animator State Transitions]]