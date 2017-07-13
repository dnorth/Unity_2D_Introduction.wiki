### Previous > [[Scripting the Animator State Transitions]]

## Creating the Jumping Animation

This part is the same as creating the walking animation. In the `Project` view navigate to `Sprites` and collapse your `spelunky` sprite sheet. 

`Shift + Click` `spelunky_98` through `spelunky_105`. Right click and select `Create > Animation`. Name this animation `jumping` and move it to our `Animations` folder. 

![jumping animation menu](http://i.imgur.com/t5u7O4m.png)

## Connecting it to the Animator Controller

Now that we have a jumping animation, let's add it to the `Player` controller we made. Drag it into the `Animator` view and drop it down anywhere. Now [create a new `Bool` parameter](https://github.com/dnorth/Unity_2D_Introduction/wiki/The-Animator-Controller#creating-parameters) called `playerJumping`.

This will be used to control whether or not the player is jumping. Now we need to add more transitions to our state machine. And because each state connects to each other, it's going to be adding a significant number of transitions. 

## A lot more transitions! 

Right click on `idle`, `Make a transition` and click `jumping` to make a new transition **from** `idle` **to** `jumping`. Now create another transition **from** `jumping` **to** `idle`. 

Let's add new conditions to these transitions just like before but with the new parameter.

On the **from** `idle` **to** `jumping` transition, add a new condition. Change the prefilled `playerWalking` to `playerJumping` and keep it at `true`. (Also make sure to uncheck `Has Exit Time` and set `Transition Duration` to `0` for all of these transitions we're changing!)

On the **from** `jumping` **to** `idle` transition, we actually need ***TWO*** conditions to make the transition the most efficient.

Add a condition for `playerJumping` set to `false` but we also want a condition for `playerWalking` set to `false`.

This is because if we're not jumping and we're also not walking, then we want to go right back to the idle state. 

## Even ***MORE*** transitions!

Our final two transitions will be **from** `jumping` **to** `walking` and **from** `walking` **to** `jumping`. 

Click on the **from** `walking` **to** `jumping` transition and add the condition `playerJumping` is `true`. 

Then click on the **from** `jumping` **to** `walking` transition and make two conditions: `playerJumping` is `false` and `playerWalking` is `true`
  * If we are in the jumping state and we stop jumping, but we are now walking forward, we will immediately transition to the `walking` state

![jumping to walking transition](http://i.imgur.com/d4QaDJ5.png)

Now that we've created our triangle of transitions, let's jump over to our `MovementController` script to add the functionality! 

### Next > [[Scripting the Jump]]