Author: Eric Fernandes

Last Updated: 07/12/2023

## Overview
A unity shader graph that creates a dissolving effect, along with several scripts being related/attached to the graph that help apply the effect on the object with the given shader.

## Dependencies
* Dissolve Script
* Dissolve Trigger Script
* Trigger Movement Script
* Trigger Dis Script
* Dissolve Shader Graph

## Contents
* Use Case
* Breakdown of Shader/Texture/Material
  - Graph
    - Nodes
  - Dissolve Script
    - Using Statements
    - Class Declaration
    - Variables
      - Material NewRockDissolve
      - Float dissolveAmount
      - Float dissolveSpeed
      - Bool isDissolving
      - Bool isTriggered
    - Start()
    - Update()
    - StartDissolve()
    - StopDissolve()
* Future Expansion
* Full Code Reference