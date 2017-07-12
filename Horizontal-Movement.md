### Previous > [[Setting Up Platform Collisions]]

## Hello World!

Open the `Scripts` folder in your `Project` view and right click. Navigate to `Create -> C# Script`. This will create a new script that we will use to control our character. Let's name it `MovementController` and then double click on it to open it. 

The script will open up Visual Studio if you have it installed, or MonoDevelop by default. When we inspect the script we'll notice that a class already exists (the following code will go _inside_ that class) and two pre-existing functions: `void Start()` and `void Update()`.

`void Start()` is a function that is called only once when the object is instantiated (or... started) and `void Update()` is called once per frame.

## Horizontal Input

```C#
    //1
    public float speedFactor = 5.0f;

    //2
    private Rigidbody2D rigidBody;

    //3
    void Start () {
        rigidBody = GetComponent<Rigidbody2D>();
    }

    void Update () {
        //4
        float walkingInput = Input.GetAxisRaw("Horizontal");

        //5
        rigidBody.velocity = new Vector2(walkingInput * speedFactor, rigidBody.velocity.y);
    }
```
This snippet shows the code that we will be adding for this section and the comments show corresponding numbers that we'll use to break the block down. 

Here we've: 
 1. Defined a `float` (decimal number) that we'll use as a factor to determine how fast our hero can go. It is `public` so that the Unity editor can access it and so it can be changed in the GUI. We'll touch back on this later. 
 2. Defined a `private` variable to access our `Rigidbody2D` component and called it `rigidBody`. It's private so that other classes can't just go messing with its properties.
 3. Initialized the `rigidBody` variable once our scene `Start()`s up. We will get the `Rigidbody2D` component of the object this script is attached to. (This means that you will get an error if you put this script on something that does _not_ have a `Rigidbody2D` component) 
 4. Defined a local `float` called `walkingInput` that will give us the `Horizontal` axis that is inputted by the user. This is a pre-defined Unity axis that works with the left and right arrows, the `A` and `D` keys and joysticks. (For more information please reference the [Unity Scripting API: Input](https://docs.unity3d.com/ScriptReference/Input.html))
    * ❗Tip: we are calling `Input.GetAxisRaw` instead of `Input.GetAxis`. `Input.GetAxis` would give us a gradual incline the more we held the button down, to a max of `1`. `Input.GetAxisRaw` gives us either a `0` or a `1`, so our hero can run at full speed from the beginning and not have to ramp up to it.
 5. Set the velocity of our `Rigidbody2D` component to be a new [Vector2](https://docs.unity3d.com/ScriptReference/Vector2.html) where the X (or Horizontal) velocity is equal to our `walkingInput` multiplied by our `speedFactor` and our Y (or vertical) velocity is equal to whatever the velocity of the `Rigidbody2D` component is (`rigidBody.velocity.y`)
    * ❗Tip: There are a few ways to move this character, and since we want the character to move instantly without any ramp-up, we have chosen to update his velocity directly. Later we'll show a different example of movement by adding force to the character, instead of changing the velocity directly.

### Errors?! Help! 
If at any point you have any errors with the code you're writing, please [reference the code file in this project.](https://github.com/dnorth/Unity_2D_Introduction/blob/master/2D_Intro/Assets/Completed/Scripts/PlayerController.cs) While the file may have more than what you need at this point, it will hopefully be a guide to show you where you might have gone wrong. 

### Next > [[Connecting Movement to the Scene]]