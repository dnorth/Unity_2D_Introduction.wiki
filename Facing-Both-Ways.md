### Previous > [[Connecting Movement to the Scene]]

## Being an Ambiturner

To fix number our Ambiturning problem, let's hop back into the movement script. We can have him flip around by editing the transform of the sprite. We will apply a negative scale to the X (horizontal) axis and it will flip the character for us. 

```C#
    public float speedFactor = 5.0f;
    private Rigidbody2D rigidBody;

    //1
    private bool facingRight = true;

    void Start () {
        rigidBody = GetComponent<Rigidbody2D>();
    }

    void Update () {
        float walkingInput = Input.GetAxisRaw("Horizontal");
        rigidBody.velocity = new Vector2(walkingInput * speedFactor, rigidBody.velocity.y);

        //2
        if ( walkingInput > 0 && !facingRight)
        {
            FlipFacing();
        }
        else if ( walkingInput < 0 && facingRight)
        {
            FlipFacing();
        }
    }

    //3
    void FlipFacing()
    {
        facingRight = !facingRight;
        transform.localScale = new Vector2(-transform.localScale.x, transform.localScale.y);
    }
```

Here's our new and improved `MovementController` class. We've: 

1. Added a new `bool`ean (`true` or `false`) variable called `facingRight` that we will intialize with the value `true` since our hero faces right at the start. 
2. Added a few conditions:
    * If we pressed the key to go to the right (`walkingInput > 0`) AND if we're not facing right already (`!facingRight`) then we will call a method called `FlipFacing()` which we'll define later
    * If we pressed the key to go to the left (`walkingInput < 0`) AND if we're facing right (`facingRight`) then we will call that same `FlipFacing()` method which will flip our hero's sprite
3. Defined that `FlipFacing()` method. This is what is being called. In this method we are doing two things:
    * Setting `facingRight` to what it was not before `!facingRight` (if `true` it's now `false`, visa versa) 
    * Setting the `localScale` of the `transform` we are attached to to be a new `Vector2` where the `X (Horizontal)` value is the negative version of what it was before `-transform.localScale.x` and the `Y (Vertical)` value to the same as it was before `transform.localScale.y`

Now we can go back to our Unity Editor and hit `Play` since our script is already attached to our hero. 

If all goes well, our hero should now flip back and forth when hitting the left and right keys. Now we need to figure out how to get him to actually _look_ like he's walking!

![Ambiturning](https://zippy.gfycat.com/GraciousAmpleLaughingthrush.gif)

### Next > [[Animating the Walk]]