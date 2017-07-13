### Previous > [[The Animator Controller]]

## Making the Real Connection

```C#
    public float speedFactor = 5.0f;

    //1
    private Animator animator;
    private Rigidbody2D rigidBody;
    private bool facingRight = true;

    void Start()
    {
        //2
        animator = GetComponent<Animator>();
        rigidBody = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float walkingInput = Input.GetAxisRaw("Horizontal");

        //3
        animator.SetBool("playerWalking", walkingInput != 0);

        rigidBody.velocity = new Vector2(walkingInput * speedFactor, rigidBody.velocity.y);

        if (walkingInput > 0 && !facingRight)
        {
            FlipFacing();
        }
        else if (walkingInput < 0 && facingRight)
        {
            FlipFacing();
        }
    }

    void FlipFacing()
    {
        facingRight = !facingRight;
        transform.localScale = new Vector2(-transform.localScale.x, transform.localScale.y);
    }
```

Here's our updated code. We didn't add much but here we've: 

1. Declaring a new private `Animator` variable called `animator`
2. Initialized `animator` on start to be the `Animator` component on the `GameObject` this script is attached to
    * &#x26a0; Warning: Remember that this means that if the `GameObject` this script is attached to does not have an `Animator` on it, this will cause an error
3. Added a statement that calls a function on our [animator](https://docs.unity3d.com/ScriptReference/Animator.html) to set the `bool`ean value `playerWalking` equal to `walkingInput != 0`
    * ❗Tip: `walkingInput != 0` is an expression that will return `true` if the hero is moving and `false` if the hero is not moving

## Bringing it Back Home

Save this script, and everything should be connected properly now! Let's press `Play` back in the Unity Editor and see what we get!

![Walking Animation Success](https://zippy.gfycat.com/MiserlyChillyBunting.gif)

(For a better view of this very tiny gif, click [here](https://gfycat.com/MiserlyChillyBunting))

It works! If you have the `Animator` view open, you'll notice that it shows you when the transitions are happening. Pretty neat, right? This is also a good way to check if everything is hooked up properly. You can even force transitions to happen manually by changing the parameters by hand.
  * &#x26a0; Warning: Transitioning `playerWalking` manually will not work in our setup. This is because every time we switch it manually, our `MovementController` script is overriding our click. If you want to transition `playerWalking` manually, you'll have to remove the 3rd part of code we added earlier. 

### Next > [[Jumping Animation]]