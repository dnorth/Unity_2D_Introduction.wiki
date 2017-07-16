### Previous > [[Scripting the Jump]]

## Why script it?

In our current setup we have a static camera and one platform. If we wanted to add multiple platforms, we would want the camera to move predictably through the level as the hero jumped from one platform to the next. 

A fairly simple way of doing this is to just put the `Main Camera` `GameObject` as a child component of our hero. This would force the camera to follow the hero. 

But in our current setup there is a flaw with this. When we face turn to face left, we apply a negative scale to the hero to have the picture turn. This would cause the child `Main Camera` component to also apply the same negative scale which effectively breaks the camera. If you wanted to get around this you would need a different strategy for facing different directions. 

The script also gives us more control over the camera in general. For example, if we want the camera to always stay at the same height and only move horizontally, then just adding it as a child to the hero object won't cut it.

## The Camera Controller

Navigate to the `Scripts` folder in the `Project` view and create a new C# script called `CameraController` (Right click -> Create -> C# Script)

The code for this camera controller is very simple:

```C#
//1
public Transform targetToFollow;

void Start () 
{
		
}
	
//2
void Update () 
{
    transform.position = new Vector3(targetToFollow.position.x, transform.position.y, transform.position.z);
}
```

Here we've:
1. Defined a public `Transform` called `targetToFollow`. In our case we're going to set this to the hero object in the editor
2. Updated the position of the transform this script is on (we're going to put it on the `Main Camera`) to be the same as it was before, but just changing the x position to the `targetToFollow`'s x position. 
        
    * This will give us the effect of the camera only following the hero when he is moving left and right, and not follow him when he's jumping up and down. 

### Next > [[Connecting the Camera in the Editor]]