# MovementSystem.GridBasedMovement1
###### Author: Youngju Yun
###### Last Updated: 06/11/2023
## Overview
*This script controls the X/Z movement and Y rotation of characters, objects and enemies that require grid-based movement. It forms part of the "MovementSystem".*

## Dependencies
* Tome.cs
* GameManager.cs

## Contents
* Breakdown of code
  * Variables
  * Awake()
  * TurnObject()
* Full Code Reference

## Breakdown of Code
## Variables
```C#
    private Vector3 origPos, targetPos;
    public float hoverDuration = 0.25f;
    public float rayLength = 1.25f;
    public bool isMoving = false;
    public bool lockRotation = false;
    public bool ignoreCollider = false;
    private GameManager gameManager;
```
**Vector3 origPos/targetPos:**
origPos is the position of the target object before it moves, targetPos is the location that the target object will travel to.

**float hoverDuration:**
This is the transit time taken for the target object to move from their origPos to targetPos. A value of 0.25f means that the object will take 0.25 seconds to travel between the positions.

**float rayLength:**
This is the length of the ray that is cast during Physics.Raycast() to determine whether a collision will happen on the requested movement to targetPos.

**bool isMoving:**
A boolean that is set true at the beginning of the MoveObject() coroutine to override the player input and other automated functions during the transit time.

**bool lockRotation:**
A boolean set during the MoveObject() coroutine.

**bool ignoreCollider:**
A boolean that allows an object to clip through the walls. Can be used for debugging or for enemies that need to pass through objects.

**GameManager gameManager:**
A standard reference to the GameManager.cs - not used in current build.


## Awake()
```C#
    void Awake()
    {
        gameManager = GameObject.FindObjectOfType<GameManager>().GetComponent<GameManager>();
    }
```
Finds the gameManager from the active scene and stores a reference to it. Not currently used in this build.

## TurnObject()

```C#
public IEnumerator TurnObject(Vector3 direction)
    {
        float elapsedTime = 0;
        Vector3 targetDirection = new Vector3(direction.x - transform.position.x, 0, direction.z - transform.position.z);
        while (elapsedTime < hoverDuration)
        {
            transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / hoverDuration));
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / hoverDuration));
    }
```
```C#
// Youngju i do not understand this, you need to write this one.
```

A coroutine to handle the rotation of the target object.
A new Vector3 is created to set a "targetDirection". It takes in the parameter parsed when "TurnObject()" is called.

*N.B - This coroutine is called outside of this script.*


## MoveObject()

A coroutine to handle the movement of the target object. A breakdown of this codeblock is shown after the full version below.

*N.B - This coroutine is called outside of this script.*

```C#
public IEnumerator MoveObject(Vector3 direction)
    {
        if(!isMoving){
            isMoving = false;
            float elapsedTime = 0;
            origPos = transform.position;
            targetPos = origPos + direction;

            if (!Physics.Raycast(transform.position, direction, rayLength) || ignoreCollider)
            {
                isMoving = true;
            }

            if (isMoving)
            {
                while (elapsedTime < hoverDuration)
                {
                    transform.position = Vector3.Lerp(origPos, targetPos, (elapsedTime / hoverDuration));
                    if (!lockRotation)
                    {
                        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(direction), (elapsedTime / hoverDuration));
                    }

                    elapsedTime += Time.deltaTime;
                    yield return null;
                }

                transform.position = targetPos;

                if (!lockRotation)
                {
                    transform.rotation = Quaternion.LookRotation(direction);
                }
            }
        }
        
        isMoving = false;
        yield return null;
    }
```
### MoveObject() Initializing Variables
```C#
 if(!isMoving){
            float elapsedTime = 0f;
            origPos = transform.position;
            targetPos = direction + origPos;
```
The codeblock is mostly contained within an "if(!isMoving)" statement to ensure code is only executed while the object is stationary.
* float elapsedTime is restarted by setting it to 0.
* origPos is set to the current transform.position.
* targetPos takes the "direction" parameter fed into the coroutine and adds it to the origPos

### MoveObject() Check for collision via Physics.Raycast()

```C#
if (!Physics.Raycast(transform.position, direction, rayLength) || ignoreCollider)
            {
                isMoving = true;
            }
```
A ray is cast between the "transform.position" and "direction" at a set length. If the ray hits something, or we have the "ignoreCollider" bool set for debugging or edge cases (e.g enemies traveling through objects), isMoving is set to true.


### MoveObject() Execute transition via Vector3.Lerp and Quaternion.Slerp

```C#
if (isMoving)
            {
                while (elapsedTime < hoverDuration)
                {
                    transform.position = Vector3.Lerp(origPos, targetPos, (elapsedTime / hoverDuration));
                    if (!lockRotation)
                    {
                        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(direction), (elapsedTime / hoverDuration));
                    }

                    elapsedTime += Time.deltaTime;
                    yield return null;
                }
```
A while loop that runs for the duration of "hoverDuration" (a float determining how long the transition from origPos to targetPos should take).

The object Lerps between origPos and targetPos over the "elapsedTime" divided by "hoverDuration" in order to set the transition value to a percentage of completion.

In cases where objects are not supposed to rotate (e.g. player holding book, the book itself, grabbed objects) their rotation is locked. If the object does not have locked rotation, we rotate them towards their direction of travel via Quaternion.Slerp.

During the while loop, elapsedTime increases.

### MoveObject() Failsafe - teleport to target
```C#
                transform.position = targetPos;

                if (!lockRotation)
                {
                    transform.rotation = Quaternion.LookRotation(direction);
                }
```
If for any reason the while loop has ended but the object has not reached its intended location, a failsafe system to teleport the object to targetPos and set it's final rotation is executed.

### MoveObject() End Coroutine
```C#
        isMoving = false;
        yield return null;
```
After the while loop has ended and all moving has been completed, isMoving is set to false and the coroutine is ended.

## Full Code Reference
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GridBasedMovement1 : MonoBehaviour
{
    //This script handles basic grid based movement ONLY. No other actions go here.
    private Vector3 origPos, targetPos;
    public float hoverDuration = 0.25f;
    public float rayLength = 1.25f;
    public bool isMoving = false;
    public bool lockRotation = false;
    public bool ignoreCollider = false;
    private GameManager gameManager;

    //Finds GameManager from the scene and gets component from the start of the game
    void Awake()
    {
        gameManager = GameObject.FindObjectOfType<GameManager>().GetComponent<GameManager>();
    }

    //Turns Object at set direction
    public IEnumerator TurnObject(Vector3 direction)
    {
        float elapsedTime = 0;
        Vector3 targetDirection = new Vector3(direction.x - transform.position.x, 0, direction.z - transform.position.z);
        while (elapsedTime < hoverDuration)
        {
            transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / hoverDuration));
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / hoverDuration));
    }

    //Moves Object at set direction
    private IEnumerator MoveObject(Vector3 direction)
    {
        if(!isMoving){
            isMoving = false;
            float elapsedTime = 0;
            origPos = transform.position;
            targetPos = origPos + direction;

            //Running Raycast to check whether any colliders are in the way
            if (!Physics.Raycast(transform.position, direction, rayLength) || ignoreCollider)
            {
                isMoving = true;
            }
// MoveDirection() Execute transition via Vector3.Lerp and Quaternion.Slerp
            if (isMoving)
            {
                while (elapsedTime < hoverDuration)
                {
                    transform.position = Vector3.Lerp(origPos, targetPos, (elapsedTime / hoverDuration));
                    if (!lockRotation)
                    {
                        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(direction), (elapsedTime / hoverDuration));
                    }

                    elapsedTime += Time.deltaTime;
                    yield return null;
                }
// MoveObject() Failsafe - teleport to target
                transform.position = targetPos;

                if (!lockRotation)
                {
                    transform.rotation = Quaternion.LookRotation(direction);
                }
            }
        }
// MoveObject() End Coroutine       
        isMoving = false;
        yield return null;
    }
}

```