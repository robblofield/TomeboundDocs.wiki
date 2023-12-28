# Gameplay.MimicEnemy
###### Author: Shahrzad Beevis
###### Last Updated: 04/12/2023
## Overview
* A script that controls a 'mimic enemy', making the GameObject it is attached to mimic and mirror the players movements based on movement direction.

## Dependencies
N/A

## Contents
* Use case
* Breakdown of code
  * Using Statements
  * Class Declaration
  * Variables
  * Method/Start()
  * Method/Update()
* Future Expansion
* Full Code Reference

## Use case
This script can be employed to create a challenging enemy that mimics the movements of two player characters.

## Breakdown of Code
## Using Statements
```C#
using UnityEngine;
```
## Class Declaration
```C#
public class MimicEnemy : MonoBehaviour
```
## Variables
```C#
[SerializeField] private GameObject playerObject1; 
[SerializeField] private GameObject playerObject2; 

private Transform playerTransform;
private bool isFollowing = true; 
private Vector3 previousPlayerPosition;

public float movementSpeed = 5f; 
```
**[SerializeField] private GameObject playerObject1 & [SerializeField] private GameObject playerObject2:**

These lines declare two private GameObject variables, playerObject1 and playerObject2 - both of which are editable within the inspector where the relevant GameObjects will be applied.

**private Transform playerTransform:**

This variable will be used to store the Transform component of the player GameObject that the MimicEnemy is currently following.

**private bool isFollowing = true:**

Declares a private boolean variable isFollowing and initialises it to true. This variable is used to control whether the enemy is actively following the player or not.

**private Vector3 previousPlayerPosition:**

Declares a private variable previousPlayerPosition of type Vector3. This variable will store the position of the player in the previous frame. It is used to calculate the movement direction of the player, enabling the enemy to mimic the player's movements.

**public float movementSpeed = 5f:**

Declares a public float variable movementSpeed and initializes it to 5f. This variable determines the speed at which the enemy mimics the player's movement and is editable within the inspector.

## Start()
```C#
    void Start()
{
    if (playerObject1 == null || playerObject2 == null)
    {
        Debug.LogError("Player GameObjects not assigned to MimicEnemy script");
        return;
    }

    playerTransform = playerObject1.transform;
    previousPlayerPosition = playerTransform.position;
}

```
This method is executed once when the script starts. It checks if both player GameObjects are assigned. If they are not, it logs an error to the console and exits the Start method. It then sets playerTransform to the Transform component of playerObject1 and initialises previousPlayerPosition to the starting position of the selected player.

## Update()
```C#
    void Update()
{
    if (isFollowing)
    {
        Vector3 movementDirection = playerTransform.position - previousPlayerPosition;
        
        movementDirection.z = -movementDirection.z;

        Vector3 targetPosition = transform.position + movementDirection;
        transform.position = Vector3.MoveTowards(transform.position, targetPosition, Time.deltaTime * movementSpeed);

        previousPlayerPosition = playerTransform.position;
    }

    if (playerObject1.GetComponent<gridBasedMovement>().isMoving)
    {
        playerTransform = playerObject1.transform;
    }
    else if (playerObject2.GetComponent<gridBasedMovement>().isMoving)
    {
        playerTransform = playerObject2.transform;
    }
}

```

This method is executed every frame. It starts by checking if isFollowing is true, if so it then calculates the movement direction based on the change in the player's position. The method also inverts the movement on the z-axis allowing the enemy to move closer to you as you move through the map. It then mimics the player's movement by updating the enemy's position using Vector3.MoveTowards and updates previousPlayerPosition for the next frame. Following this it checks if either player is currently moving (isMoving is part of the gridBasedMovement script) - If playerObject1 is moving, it updates playerTransform to target playerObject1. If playerObject2 is moving, it updates playerTransform to target playerObject2.

## Future Expansion
N/A


## Full Code Reference
```C#
using UnityEngine;

public class MimicEnemy : MonoBehaviour
{
    [SerializeField] private GameObject playerObject1; 
    [SerializeField] private GameObject playerObject2; 

    private Transform playerTransform;
    private bool isFollowing = true; 
    private Vector3 previousPlayerPosition;

    public float movementSpeed = 5f; 

    void Start()
    {
        if (playerObject1 == null || playerObject2 == null)
        {
            Debug.LogError("Player GameObjects not assigned to MimicEnemy script");
            return;
        }

        playerTransform = playerObject1.transform;
        previousPlayerPosition = playerTransform.position;
    }

    void Update()
    {
        if (isFollowing)
        {
            Vector3 movementDirection = playerTransform.position - previousPlayerPosition;

            movementDirection.z = -movementDirection.z;

            Vector3 targetPosition = transform.position + movementDirection;
            transform.position = Vector3.MoveTowards(transform.position, targetPosition, Time.deltaTime * movementSpeed);

            previousPlayerPosition = playerTransform.position;
        }

        if (playerObject1.GetComponent<gridBasedMovement>().isMoving)
        {
            playerTransform = playerObject1.transform;
        }
        else if (playerObject2.GetComponent<gridBasedMovement>().isMoving)
        {
            playerTransform = playerObject2.transform;
        }
    }

   
}



```