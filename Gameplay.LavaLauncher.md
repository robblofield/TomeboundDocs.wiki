# Gameplay.LavaLauncher
###### Author: Joel O'Halloran
###### Last Updated: 03/01/2024
## Overview
* A script that launches a lava enemy out of the ground from one tile to another using the slerp function.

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
  * Method/ArcLoop()
  * Method/StartEnemy()
  * Method/OnCollisionEnter(Collision collision)
* Future Expansion
* Full Code Reference

## Use case
This is currently being used to add another element of difficulty to a level by giving the player an extra enemy to pass without taking damage.

## Breakdown of Code
## Using Statements
```C#
// Paste in your "Using" statements.
using System.Collections;
using UnityEngine;
```


## Class Declaration
```C#
public class LavaLauncher : MonoBehaviour
```

## Variables
```C#
public Transform jumpStart;
public Transform jumpEnd;

public float dist;

public GameObject enemy;
private GameObject currentInstance;

public float journeyTime = 1.0f;
public float respawnTime;
private float startTime;
public float length;
```
**GameObject exampleGo:**
A description of what this variable is used for.

**Vector3 exampleDest:**
A description of what this variable is used for.

repeat for all variables...

## Method/Function_1()
```C#
    void Method/Function_1()
    {
        // code from Method/Function_1
    }
```
Describe what is happening in the method/function. Explain each line of code and how/why it is used.

repeat for all methods/functions in the script....


## Future Expansion
Describe any plans to expand the script in the future with further functionality

## Full Code Reference
Paste the full script below within the code block area.
```C#
//Paste the full code here


```