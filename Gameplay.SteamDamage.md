# Gameplay.SteamDamage
###### Author: Shahrzad Beevis
###### Last Updated: 02/05/2024
## Overview
*A script that controls the damage effect that a steam column has on an object.*

## Dependencies
* Slab.prefab
* Health.cs

## Contents
* Use case
* Breakdown of code
  * Using Statements
  * Class Declaration
  * Variables
  * Method/OnTriggerEnter(Collider collision)
* Future Expansion
* Full Code Reference

## Use case
This script can be used to damage players, enemies and objects with steam columns.

## Breakdown of Code
## Using Statements
```C#
using UnityEngine;
```
## Class Declaration
```C#
public class SteamDamage : MonoBehaviour
```
## Variables
```C#
N/A
```

## OnTriggerEnter(Collider collision)
```C#
   private void OnTriggerEnter(Collider collision)
{
    if (collision.gameObject.tag == "Player")
    {
        var healthComponent = collision.GetComponent<Health>();
        if (healthComponent != null)
        {
            healthComponent.TakeDamage(1);
            Debug.Log("Player took damage!");
        }
        else
        {
            Debug.LogWarning("Player object doesn't have a Health component!");
        }
    }
    
    if (collision.gameObject.tag == "Barrel")
    {
        Destroy(collision.gameObject);
    }

}

```
This method..

## Future Expansion
N/A


## Full Code Reference
```C#
using UnityEngine;

public class SteamDamage : MonoBehaviour
{
    private void OnTriggerEnter(Collider collision)
    {
        if (collision.gameObject.tag == "Player")
        {
            var healthComponent = collision.GetComponent<Health>();
            if (healthComponent != null)
            {
                healthComponent.TakeDamage(1);
                Debug.Log("Player took damage!");
            }
            else
            {
                Debug.LogWarning("Player object doesn't have a Health component!");
            }
        }
        
        if (collision.gameObject.tag == "Barrel")
        {
            Destroy(collision.gameObject);
        }


    }

}

```