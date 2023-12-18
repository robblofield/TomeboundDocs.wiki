# Systems.loot
> 
Author: Xander Neale

Updated: 18/12/2023

## Overview

This is a script that manages Loot, creating the gems spawned from broken objects

## Dependencies

None

## Contents 

* Use case
* Breakdown of code
   * Using variables
   * Variables
   * Class Declaration
* Future Expansion
* Full code reference

## Use Case

This Script will be used in Shops and when objects are destroyed and keeping the value between values

## Breakdown of code

## Using variables
`using System.Collections;`<br> 
`using System.Collections.Generic;`<br> 
`using UnityEngine;`<br>

## Variables
`public int MaxJem = 10;`<br>
`public int CurrentJem;`<br>
`public void GetJem()`<br>
`public void LoseJem()`<br>

**Public int Max Jem:**
Public Integer Max Jem is the variable that sets the max number the CurrentJem variable can reach.

**public int CurrentJem:**
Public Integer Current Jem is the variable that holds the current number of Jems the player has.

**public void GetJem():**
This variable can be assigned to a trigger to increase CurrentJem by 1.

**public void LoseJem():**
This variable can be assigned to a trigger to Decreased CurrentJem by 1.

## Class Declaration
`public class Money : MonoBehaviour`

The Jem Class contains the variables MaxJem,CurrentJem,GetJem and LoseJem and a if statement that checks CurrentJem.

## The if statements that checks CurrentJem

`void Update()
{
    if (CurrentJem <= 0) ;
    {
        CurrentJem = 0;
      
    }
    if (CurrentJem >= MaxJem) ;
    {
        CurrentJem = MaxJem;
    }
}`

These statements keeps CurrentJem above 0 and below MaxJem to prevent future possible errors related to the Jem number.

## Future expansion

* Intergration with shops

* Script to also include items, cosmetics and compendium items

## Full code reference









