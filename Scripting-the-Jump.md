### Previous > [[Jumping Animation]]

## Let's get Vertical!

```C#
    public float speedFactor = 5.0f;
    
    //1
    public float jumpFactor = 300;

    private bool grounded = true;

    private Animator animator;
    private Rigidbody2D rigidBody;
    private bool facingRight = true;

    void Start()
    {
        animator = GetComponent<Animator>();
        rigidBody = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float walkingInput = Input.GetAxisRaw("Horizontal");
        
        //2
        float jumpingInput = Input.GetAxisRaw("Vertical");

        animator.SetBool("playerWalking", walkingInput != 0);

        //3
        animator.SetBool("playerJumping", !grounded);

        rigidBody.velocity = new Vector2(walkingInput * speedFactor, rigidBody.velocity.y);

        //4
        if (jumpingInput > 0 && grounded)
        {
            rigidBody.AddForce(Vector2.up * jumpFactor);
            grounded = false;
        }

        if (walkingInput > 0 && !facingRight)
        {
            FlipFacing();
        }
        else if (walkingInput < 0 && facingRight)
        {
            FlipFacing();
        }
    }

    //5
    void OnCollisionEnter2D(Collision2D coll)
    {
        grounded = true;
    }

    void FlipFacing()
    {
        facingRight = !facingRight;
        transform.localScale = new Vector2(-transform.localScale.x, transform.localScale.y);
    }
```

This is what the final version of our `MovementController` script is going to look like. There are five critical spots of code that we added to get our jump to work properly. Because this is a little more involved, i'm going to change the format a bit from our previous code snippet explanations. 

## Declare, Instantiate, Animate!

Parts 1-3 should look familiar by now. 

We are first declaring a `jumpFactor` of type `float`, making it public so we can change it in the editor if we want, and instantiating it to `300`. 

We are also declaring a `bool` variable called `grounded` which will tell us if the hero is on the ground or not. Since we start on the ground, we'll set it to `true`.
  * ❗Tip: if your hero does *not* start on the ground, then you'll want to set this to `false`

Then we're getting the Vertical input from [Input.GetAxisRaw](https://docs.unity3d.com/ScriptReference/Input.GetAxisRaw.html) and saving it into `jumpingInput`. 

And lastly we're using our `animator.SetBool` to set `playerJumping` on `!grounded`. So if we are not on the ground, then the player is jumping. We'll define what it means to be `grounded` in a little bit. 

## Adding Force!

Part 4 is checking if `jumpingInput > 0` (The user is pressing the jump button) and `grounded` (The hero is on the ground). If both of these conditions are met, then we are going to allow our hero to jump. 
  * ❗Tip: If we didn't have the `grounded` check, then our hero would be allowed to jump forever and he would just FLY off the screen immediately. Try it out for some fun!

So assuming we are allowed to jump, we are going to actually add force to our `rigidBody` this time instead of setting its velocity directly like we did above. 

Because `RigidBody2D` is a physics-based motion model, this is really the intended way to use it. But since for walking we want an immediate speed change and not a ramping speed change, we didn't add force. 

The reason why jumping is different from walking is because if we can apply just one frame's worth of force to the hero, he can jump up and down in a nice controlled arc. 

So our statement `rigidBody.AddForce(Vector2.up * jumpFactor)` is just saying "Add force to our rigidbody only to the y-axis ([Vector2.up](https://docs.unity3d.com/ScriptReference/Vector2-up.html)) multiplied by the jump factor". 

Then we set `grounded = false`. Once we've jumped, we're not going to allow any more jumps until `grounded = true`. Part 5 will do the setting back to true for us. 

## OnCollisionEnter2D

Part 5 is a built-in Unity function inherited from the MonoBehaviour base class. If that didn't make any sense to you then don't worry about it! All i'm saying is that it's a function that unity already knows about and will be called whenever a certain condition is met. 
  * ⚠️ Warning: Because it's a built-in function, the signature must be typed out EXACTLY or it won't work like we expect it to. It must look like `void OnCollisionEnter2D(Collision2D [insert some variable name here])`

[OnCollisionEnter2D](https://docs.unity3d.com/ScriptReference/MonoBehaviour.OnCollisionEnter2D.html) is the 2D counterpart to [OnCollisionEnter](https://docs.unity3d.com/ScriptReference/Collider.OnCollisionEnter.html) but you'll notice the function signatures are different and they act differently in different scenarios, so you can't just swap one for the other if you're trying to convert a 2D game to 3D or vice-versa. 

`OnCollisionEnter2D()` is called when the rigidbody collider of the `GameObject` this script is attached to (our hero) collides with a different object. 
   * ❗Tip: It's actually a lot more complex than that, and if you're interested in learning more specifics then check out [this link](https://docs.unity3d.com/Manual/CollidersOverview.html). At the bottom there's a chart called the "Collision action matrix" that is a great tool for predicting when this should be called. 

Currently we know the only other object that we can collide with in our scene is a platform. So our logic is easy! Whenever we collide, just set `grounded = true`. 

If, however, you were to expand the game to include other objects, you would probably need to also increase the complexity of this code's logic. But since we're not doing that right now, this is the simplest solution. 

## Back in Action!

Now that we've finished our script, let's save it and jump back into the editor to watch it all come together! 

![jumping works](https://zippy.gfycat.com/TerribleWelltodoGermanpinscher.gif)

[Larger version](https://gfycat.com/TerribleWelltodoGermanpinscher)

It totally rocks! Now you've got all of the basic mechanics down! You can use the knowledge you've gained to add more platforms or objects or animations! 

If you want to go the extra mile, however, you're going to want to make some basic updates to the way you manage your camera. That way when you move platforms it follows you. 

### Next > [[Scripting Camera Movement]]