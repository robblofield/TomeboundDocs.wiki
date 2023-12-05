# MovementSystem.GridBasedMovement1
###### Author: Youngju Yun
###### Last Updated: 05/12/2023
## Overview
*This script stores movement-related variables and controls the X/Z movement and Y rotation of characters, objects and enemies that require grid-based movement. It forms part of the "MovementSystem".*

## Dependencies
* Tome.cs
* GameManager.cs
* CollisionChecker.cs

## Contents
* Breakdown of code
  * Variables
  * Awake()
  * TurnObject()
  * MoveObject()
* Full Code Reference

## Breakdown of Code
## Variables
```C#
    private List<Vector3> origPoses = new List<Vector3>();
    private List<Vector3> targetPoses = new List<Vector3>();
    public float hoverDuration = 0.25f;
    public float rayLength = 1.25f;
    public bool isMoving = false;
    public bool xLocked;
    public bool yLocked;
    public bool movementLocked = true;
    public bool lockRotation = false;
    private GameManager gameManager;
    public List<Transform> allTransforms = new List<Transform>();
    public CollisionChecker collision;
```
**List<Vector3> origPosses:**
origPos is a list of the positions of the target object and other objects in sync before they move.

**List<Vector3> targetPoses:**
targetPos is the location that the target object and other objects in sync will travel to.

**float hoverDuration:**
This is the transit time taken for the target object to move from their origPos to targetPos. A value of 0.25f means that the object will take 0.25 seconds to travel between the positions.

**float rayLength:**
This is the length of the ray that is cast during Physics.Raycast() to determine whether a collision will happen on the requested movement to targetPos.

**bool isMoving:**
A boolean that is set true at the beginning of the MoveObject() coroutine to override the player input and other automated functions during the transit time.

**bool xLocked:**
A boolean that locks the horizontal movement of the player character. Set true if the character was named "Wizard Y".

**bool yLocked:**
A boolean that locks the vertical movement of the player character. Set true if the character was named "Wizard X".

**bool lockRotation:**
A boolean set during the MoveObject() coroutine.

**bool ignoreCollider:**
A boolean that allows an object to clip through the walls. Can be used for debugging or for enemies that need to pass through objects.

**GameManager gameManager:**
A standard reference to the GameManager.cs

**List<Transform> allTransforms:**
A list of every transform that moves simultaneously when MoveObject() coroutine has started.

**public CollisionChecker collision:**
A standard reference to the CollisionChecker.cs


## Awake()
```C#
    void Awake()
    {
        gameManager = GameObject.FindObjectOfType<GameManager>().GetComponent<GameManager>();
        allTransforms.Add(transform);
    }
```
Finds the gameManager from the active scene and stores a reference to it. Then adds its own transform to the allTransforms.

## TurnObject()

```C#
    public IEnumerator TurnObject(Vector3 direction, float duration = -1)
    {
        float elapsedTime = 0;
        Vector3 targetDirection = new Vector3(direction.x - transform.position.x, 0, direction.z - transform.position.z);
        if(duration < 0){
            duration = Mathf.Abs(hoverDuration);
        }
        while (elapsedTime < duration)
        {
            transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / duration));
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        transform.rotation = Quaternion.LookRotation(targetDirection)
    }
```

A coroutine to handle the rotation of the target object.

### TurnObject() Initializing Variables
* It resets elapsedTime variable to 0.
* It gets targetDirection by subtracting x and z axis of the direction parameter with its own position.

### TurnObject() Use custom duration or default hoverDuration
The parameter duration is originally set to -1 so that this coroutine can either be called with default hoverDuration (Absolute value) or custom duration if necessary.

### TurnObject() Execute transition via Quaternion.Slerp()
A while loop runs for the set duration (a float determining how long the transition from origPos to targetPos should take).

The object rotate between its rotation and targetDirection over the "elapsedTime" divided by "duration" in order to set the transition value to a percentage of completion, thanks to the Quaternion.Slerp().

During the while loop, elapsedTime increases.

### TurnObject() Failsafe - rotate to target direction
If for any reason the while loop has ended but the object has not reached its intended angle, a failsafe system to rotate the object to targetDirection instantly.


*N.B - This coroutine is called outside of this script.*


## MoveObject()

A coroutine to handle the movement of the target object. A breakdown of this codeblock is shown after the full version below.

*N.B - This coroutine is called outside of this script.*

```C#
    public IEnumerator MoveObject(Vector3 direction, float duration = -1)
    {
        if(!isMoving){
            isMoving = true;
            float elapsedTime = 0;
            int obstructedNum = 0;
            if(duration < 0){
                duration = hoverDuration;
            }
            Debug.Log(duration);
            for(int i = 0; i < allTransforms.Count; i++){
                //Collects all original/target positions from all the transforms in sync
                origPoses.Add(allTransforms[i].position);
                targetPoses.Add(origPoses[i] + direction);
                
                //Running Raycast to check whether any colliders are in the way
                if(collision.CheckCollidingObject(allTransforms[i], direction, null))
                {
                    obstructedNum++;
                    for(int n = 0; n < allTransforms.Count; n++){
                        if(collision.collidingObject.transform == allTransforms[n]){
                            isMoving = true;
                            obstructedNum--;
                        }
                    }
                }
            }
            if(obstructedNum > 0){
                isMoving = false;
            }
            Debug.Log(isMoving);
            Debug.Log(allTransforms);
            if (isMoving)
            {
                while (elapsedTime < duration)
                {
                    for (int i = 0; i < allTransforms.Count; i++){
                        if(targetPoses[i].x + targetPoses[i].z == origPoses[i].x + origPoses[i].z){
                            origPoses[i] = new Vector3(allTransforms[i].position.x, origPoses[i].y, allTransforms[i].position.z);
                            targetPoses[i] = new Vector3(allTransforms[i].position.x, targetPoses[i].y, allTransforms[i].position.z);
                        }
                        if(targetPoses[i].y == origPoses[i].y){
                            origPoses[i] = new Vector3(origPoses[i].x, allTransforms[i].position.y, origPoses[i].z);
                            targetPoses[i] = new Vector3(targetPoses[i].x, allTransforms[i].position.y, targetPoses[i].z);
                        }
                        allTransforms[i].position = Vector3.Lerp(origPoses[i], targetPoses[i], (elapsedTime / duration));
                        if (!lockRotation && allTransforms.Count <= 1)
                        {
                            allTransforms[i].rotation = Quaternion.Slerp(allTransforms[i].rotation, Quaternion.LookRotation(direction), (elapsedTime / duration));
                        }
                        
                        
                        
                    }
                    elapsedTime += Time.deltaTime;
                    yield return null;
                }
                
                for (int i = 0; i < allTransforms.Count; i++){
                    allTransforms[i].position = targetPoses[i];
                    if (!lockRotation && allTransforms.Count <= 1)
                    {
                        allTransforms[i].rotation = Quaternion.LookRotation(direction);
                    }
                    
                }
            }
            origPoses.Clear();
            targetPoses.Clear();
        }
        
        isMoving = false;
        // Debug.Log("Movement Completed");
        yield return null;
    }
```
### MoveObject() Initializing Variables
The codeblock is mostly contained within an "if(!isMoving)" statement to ensure code is only executed while the object is stationary.
* Boolean isMoving is set to true.
* float elapsedTime is restarted by setting it to 0.
* origPos is set to the current transform.position.
* targetPos takes the "direction" parameter fed into the coroutine and adds it to the origPos

### MoveObject() Use hoverDuration or custom duration
The parameter duration is originally set to -1 so that this coroutine can either be called with default hoverDuration (Absolute value) or custom duration if necessary.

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
    //This script requires CollisionChecker.cs to funtion properly.
    private List<Vector3> origPoses = new List<Vector3>();
    private List<Vector3> targetPoses = new List<Vector3>();

    public float hoverDuration = 0.25f;
    public float rayLength = 1.25f;
    public bool isMoving = false;
    public bool xLocked;
    public bool yLocked;
    public bool movementLocked = true;
    public bool lockRotation = false;
    private GameManager gameManager;

    //Variable for all transforms in sync
    public List<Transform> allTransforms = new List<Transform>();

    //Reference for Collision Checker
    public CollisionChecker collision;


    //Finds GameManager from the scene and gets component from the start of the game
    void Awake()
    {
        gameManager = GameObject.FindObjectOfType<GameManager>().GetComponent<GameManager>();
        allTransforms.Add(transform);
    }

    //Turns Object at set direction
    public IEnumerator TurnObject(Vector3 direction, float duration = -1)
    {
        float elapsedTime = 0;
        Vector3 targetDirection = new Vector3(direction.x - transform.position.x, 0, direction.z - transform.position.z);
        if(duration < 0){
            duration = Mathf.Abs(hoverDuration);
        }
        while (elapsedTime < duration)
        {
            transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / duration));
            elapsedTime += Time.deltaTime;
            yield return null;
        }
        transform.rotation = Quaternion.Slerp(transform.rotation, Quaternion.LookRotation(targetDirection), (elapsedTime / duration));
    }

    //Moves Object at set direction
    public IEnumerator MoveObject(Vector3 direction, float duration = -1)
    {
        if(!isMoving){
            isMoving = true;
            float elapsedTime = 0;
            int obstructedNum = 0;
            if(duration < 0){
                duration = hoverDuration;
            }
            Debug.Log(duration);
            for(int i = 0; i < allTransforms.Count; i++){
                //Collects all original/target positions from all the transforms in sync
                origPoses.Add(allTransforms[i].position);
                targetPoses.Add(origPoses[i] + direction);
                
                //Running Raycast to check whether any colliders are in the way
                if(collision.CheckCollidingObject(allTransforms[i], direction, null))
                {
                    obstructedNum++;
                    for(int n = 0; n < allTransforms.Count; n++){
                        if(collision.collidingObject.transform == allTransforms[n]){
                            isMoving = true;
                            obstructedNum--;
                        }
                    }
                }
            }
            if(obstructedNum > 0){
                isMoving = false;
            }
            Debug.Log(isMoving);
            Debug.Log(allTransforms);
            if (isMoving)
            {
                while (elapsedTime < duration)
                {
                    for (int i = 0; i < allTransforms.Count; i++){
                        if(targetPoses[i].x + targetPoses[i].z == origPoses[i].x + origPoses[i].z){
                            origPoses[i] = new Vector3(allTransforms[i].position.x, origPoses[i].y, allTransforms[i].position.z);
                            targetPoses[i] = new Vector3(allTransforms[i].position.x, targetPoses[i].y, allTransforms[i].position.z);
                        }
                        if(targetPoses[i].y == origPoses[i].y){
                            origPoses[i] = new Vector3(origPoses[i].x, allTransforms[i].position.y, origPoses[i].z);
                            targetPoses[i] = new Vector3(targetPoses[i].x, allTransforms[i].position.y, targetPoses[i].z);
                        }
                        allTransforms[i].position = Vector3.Lerp(origPoses[i], targetPoses[i], (elapsedTime / duration));
                        if (!lockRotation && allTransforms.Count <= 1)
                        {
                            allTransforms[i].rotation = Quaternion.Slerp(allTransforms[i].rotation, Quaternion.LookRotation(direction), (elapsedTime / duration));
                        }
                        
                        
                        
                    }
                    elapsedTime += Time.deltaTime;
                    yield return null;
                }
                
                for (int i = 0; i < allTransforms.Count; i++){
                    allTransforms[i].position = targetPoses[i];
                    if (!lockRotation && allTransforms.Count <= 1)
                    {
                        allTransforms[i].rotation = Quaternion.LookRotation(direction);
                    }
                    
                }
            }
            origPoses.Clear();
            targetPoses.Clear();
        }
        
        isMoving = false;
        // Debug.Log("Movement Completed");
        yield return null;
    }
}


```