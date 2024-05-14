# Gameplay.BossController
###### Author: Shahrzad Beevis
###### Last Updated: 14/05/2024
## Overview
*A script that manages the behaviour and state transitions of a boss character in game. It encapsulates various functionalities such as health management, state handling, input processing and interactions with the environment.*

## Dependencies
N/A

## Contents
* Use case
* Breakdown of code
  * Using Statements
  * Enum Declaration
  * Class Declaration
  * Variables
  * Method/Start()
  * Method/Update()
  * Method/HandleStateLogic()
  * Method/HandleStateSwitchInput()
  * Method/DamageBoss(int damage)
  * Method/OnTriggerEnter(Collider other)
  * Method/TransitionToTransformation()
  * Method/TransitionToPhase1Bomberman()
  * Method/TransitionToPhase1Confused()
  * Method/TransitionToPhase2())
  * Method/TransitionToDestruction()
  * Method/TransitionToPhase3LArmSmash()
  * Method/TransitionToPhase3RArmSmash()
  * Method/TransitionToPhase3HeadSmash()
  * Method/TransitionToDefeated()
* Future Expansion
* Full Code Reference

## Use case
The script manages the behaviour of a boss character in a Unity game, controlling its states (e.g. Patrolling, Transformation), health, damage, animations, and transitions between states based on conditions like health thresholds and user input. It also integrates with dialogue events and handles debugging and error reporting.

## Breakdown of Code
## Using Statements
```C#
using UnityEngine;
```
## Enum Declaration
```C#
public enum BossState
{
    Patrolling,
    Transformation,
    Phase1_Bomberman,
    Phase1_Confused,
    Phase2,
    Destruction,
    Phase3_Arm1Smash,
    Phase3_Arm2Smash,
    Phase3_HeadSmash,
    Defeated
}

## Class Declaration
```C#
using TMPro;
using UnityEngine;

```
## Variables
```C#

public BossState currentState = BossState.Patrolling;

[Header("Health Settings")]
[SerializeField] private int maxHealth = 120;
[SerializeField] private int currentHealth;

[Header("Thresholds")]
[SerializeField] private int transformThreshold = 100;
[SerializeField] private int phase2Threshold = 80;
[SerializeField] private int phase3Threshold = 60;
[SerializeField] private int targetHit1Threshold = 40;
[SerializeField] private int targetHit2Threshold = 20;
[SerializeField] private int targetHit3Threshold = 0;

[Header("Damage Settings")]
[SerializeField] private int waterDamage = 20;

[Header("Timers")]
[SerializeField] private int destructionDuration = 5;
[SerializeField] private int transformDuration = 5;
private float destructionTimer;

[Header("Debug")]
public TextMeshProUGUI bossStateText;

[Header("Boss Models")]
public GameObject patrollingBossModel;
public GameObject transformationBossModel;


private TileManager tileManager;
private GridBasedMovement1 playerMovement;
private FloorDetector floorDetector;
private Animator bossAnimator;

```
**[SerializeField] private GameObject playerWizardY & [SerializeField] private GameObject playerWizardX:**

These lines declare two private GameObject variables, playerWizardY and playerWizardX - both of which are editable within the inspector where the relevant GameObjects will be applied.

## Start()
```C#
void Start()
{
    currentHealth = maxHealth;
    bossAnimator = GetComponent<Animator>();
    tileManager = FindObjectOfType<TileManager>();
    if (tileManager == null)
    {
        Debug.LogError("TileManager not found in the scene. Boss behaviour may not work correctly.");
    }
    playerMovement = FindObjectOfType<GridBasedMovement1>();
    floorDetector = FindObjectOfType<FloorDetector>();
}
```


## Update()
```C#
void Update()
{
    HandleStateSwitchInput();
    HandleStateLogic();

    if (bossStateText != null)
    {
        bossStateText.text = "Boss State: " + currentState.ToString();
    }
}

```
Method explanation


## HandleStateLogic()
```C#
void HandleStateLogic()
{ 
    switch (currentState)
    {
        case BossState.Patrolling:
            bossAnimator.SetBool("isIdle", true);
            bossAnimator.SetBool("isSearching", false);
            if (currentHealth <= transformThreshold)
            {
                TransitionToTransformation();
            }
            break;
        case BossState.Transformation:
            DialogueController startDialogueController = GameObject.Find("DialogueStart").GetComponent<DialogueController>();
            if (startDialogueController != null && startDialogueController.dialogueEnded)
            {
                TransitionToPhase1Bomberman();
            }
            break;
        case BossState.Phase1_Bomberman:
            bossAnimator.SetBool("isIdle", true); 
            bossAnimator.SetBool("isSearching", false);
            if (!floorDetector.isOnFloor3)
            {
                TransitionToPhase1Confused();
            }
            break;

        case BossState.Phase1_Confused:
            bossAnimator.SetBool("isIdle", false);
            bossAnimator.SetBool("isSearching", true);
            if (currentHealth <= phase2Threshold)
            {
                TransitionToPhase2();
            }
            else if (floorDetector.isOnFloor3 && currentHealth > phase2Threshold)
            {
                currentState = BossState.Phase1_Bomberman;
                Debug.Log("Returned to Floor 3 before Phase 2 threshold. Back to Phase1_Bomberman state");
            }

            break;
        case BossState.Phase2:
            bossAnimator.SetBool("isIdle", true); 
            bossAnimator.SetBool("isSearching", false);
            if (currentHealth <= phase3Threshold)
            {
                TransitionToDestruction();
            }
            break;
        case BossState.Destruction:
            destructionTimer -= Time.deltaTime;
            if (destructionTimer <= 0f)
            {
                TransitionToPhase3LArmSmash();
            }
            break;
        case BossState.Phase3_Arm1Smash:
            if (currentHealth <= targetHit1Threshold)
            {
                TransitionToPhase3RArmSmash();
            }
            break;
        case BossState.Phase3_Arm2Smash:
            if (currentHealth <= targetHit2Threshold)
            {
                TransitionToPhase3HeadSmash();
            }
            break;
        case BossState.Phase3_HeadSmash:
            if (currentHealth <= 0)
            {
                TransitionToDefeated();
            }
            break;
        case BossState.Defeated:

            break;
    }
}
```

## HandleStateSwitchInput()
```C#
void HandleStateSwitchInput()
{
    playerMovement.xLocked = false;
    playerMovement.yLocked = false;
    
    if (Input.GetKeyDown(KeyCode.Alpha1) && currentState != BossState.Patrolling)
    {
        bossAnimator.SetBool("isIdle", true);
        bossAnimator.SetBool("isSearching", false);
        currentState = BossState.Patrolling;
        currentHealth = 120;
        Debug.Log("Switched to Patrolling state");
    }
    else if (Input.GetKeyDown(KeyCode.Alpha2) && currentState != BossState.Transformation)
    {
        currentState = BossState.Transformation;
        currentHealth = 100;
        Debug.Log("Switched to Transformation state");
        TransitionToTransformation();
    }
    else if (Input.GetKeyDown(KeyCode.Alpha3) && currentState != BossState.Phase1_Bomberman)
    {
        bossAnimator.SetBool("isIdle", true);
        bossAnimator.SetBool("isSearching", false);
        currentState = BossState.Phase1_Bomberman;
        currentHealth = 100;
        Debug.Log("Switched to Phase 1 Bomberman state");
    }
    else if (Input.GetKeyDown(KeyCode.Alpha4) && currentState != BossState.Phase1_Confused)
    {
        bossAnimator.SetBool("isIdle", false);
        bossAnimator.SetBool("isSearching", true);
        currentState = BossState.Phase1_Confused;
        currentHealth = 100;
        Debug.Log("Switched to Phase 1 Confused state");
    }
    else if (Input.GetKeyDown(KeyCode.Alpha5) && currentState != BossState.Phase2)
    {
        bossAnimator.SetBool("isIdle", true);
        bossAnimator.SetBool("isSearching", false);
        currentState = BossState.Phase2;
        currentHealth = 80;
        Debug.Log("Switched to Phase 2 state");
        if (tileManager != null)
        {
            tileManager.StartAnimating();
        }
        else
        {
            Debug.LogError("TileManager reference is null. Boss cannot start tile animation.");
        }
    }
    else if (Input.GetKeyDown(KeyCode.Alpha6) && currentState != BossState.Destruction)
    {
        currentState = BossState.Destruction;
        currentHealth = 60;
        Debug.Log("Switched to Destruction state");
        if (tileManager != null)
        {
            tileManager.StopAnimating();
        }
        else
        {
            Debug.LogError("TileManager reference is null. Boss cannot stop tile animation.");
        }
        destructionTimer = destructionDuration;
    }
    else if (Input.GetKeyDown(KeyCode.Alpha7) && currentState != BossState.Phase3_Arm1Smash)
    {
        currentState = BossState.Phase3_Arm1Smash;
        currentHealth = 60;
        Debug.Log("Switched to Phase 3 Arm 1 Smash state");
    }
    else if (Input.GetKeyDown(KeyCode.Alpha8) && currentState != BossState.Phase3_Arm2Smash)
    {
        currentState = BossState.Phase3_Arm2Smash;
        currentHealth = 40;
        Debug.Log("Switched to Phase 3 Arm 2 Smash state");
    }
    else if (Input.GetKeyDown(KeyCode.Alpha9) && currentState != BossState.Phase3_HeadSmash)
    {
        currentState = BossState.Phase3_HeadSmash;
        currentHealth = 20;
        Debug.Log("Switched to Phase 3 Head Smash state");
    }
    else if (Input.GetKeyDown(KeyCode.Alpha0) && currentState != BossState.Defeated)
    {
        currentState = BossState.Defeated;
        TransitionToDefeated();
        currentHealth = 0;
        Debug.Log("Switched to Defeated state");
    }
    
    if (currentState == BossState.Transformation)
    {
        playerMovement.yLocked = true;
        playerMovement.xLocked = true;
    }
    else if (currentState == BossState.Patrolling || currentState == BossState.Defeated)
    {
        playerMovement.yLocked = true;
        playerMovement.xLocked = false;
    }
}

```


## DamageBoss(int damage)
```C#
public void DamageBoss(int damage)
{
    if (currentState == BossState.Destruction || currentState == BossState.Transformation)
    {
        Debug.Log("Boss is in Destruction or Transformation phase. Cannot take damage.");
        return;
    }

    currentHealth -= damage;
    Debug.Log("Boss took " + damage + " damage. Current health: " + currentHealth);

    if (currentState == BossState.Phase2 && currentHealth <= 0)
    {
        TransitionToDestruction();
    }
    else if (currentHealth <= 0)
    {
        TransitionToDefeated();
    }
}
```

## OnTriggerEnter(Collider other)
```C#
void OnTriggerEnter(Collider other)
{
    if (other.CompareTag("Water"))
    {
        DamageBoss(waterDamage);
        Destroy(other.gameObject); 
    }
    
}
```

## TransitionToTransformation()
```C#
void TransitionToTransformation()
{
    currentState = BossState.Transformation;
    DialogueController dialogueController = GameObject.Find("DialogueStart").GetComponent<DialogueController>();

    if (dialogueController != null)
    {
        dialogueController.StartDialogueFromScript();
    }
    else
    {
        Debug.LogError("DialogueController not found. Cannot start dialogue for transformation.");
    }

    Debug.Log("Boss entered Transformation phase");

    if (patrollingBossModel != null)
    {
        patrollingBossModel.SetActive(false);
    }

    if (transformationBossModel != null)
    {
        transformationBossModel.SetActive(true);
    }

}
```

## TransitionToPhase1Bomberman()
```C#
 void TransitionToPhase1Bomberman()
 {
     currentState = BossState.Phase1_Bomberman;
     playerMovement.xLocked = false;
     playerMovement.yLocked = false;

     bossAnimator.SetBool("isIdle", true);
     bossAnimator.SetBool("isSearching", false);

     Debug.Log("Boss entered Phase 1 Part 1");
 }
```

## TransitionToPhase1Confused()
```C#
void TransitionToPhase1Confused()
{
    currentState = BossState.Phase1_Confused;
    bossAnimator.SetBool("isIdle", false);
    bossAnimator.SetBool("isSearching", true);
    Debug.Log("Boss entered Phase 1 Part 2");
}
```

## TransitionToPhase2()
```C#
void TransitionToPhase2()
{
    currentState = BossState.Phase2;

    bossAnimator.SetBool("isIdle", true);
    bossAnimator.SetBool("isSearching", false);

    Debug.Log("Boss entered Phase 2");
    if (tileManager != null)
    {
        tileManager.StartAnimating();
    }
    else
    {
        Debug.LogError("TileManager reference is null. Boss cannot start tile animation.");
    }
}
```

## TransitionToDestruction()
```C#
void TransitionToDestruction()
{
    currentState = BossState.Destruction;
    if (tileManager != null)
    {
        tileManager.StopAnimating();
    }
    else
    {
        Debug.LogError("TileManager reference is null. Boss cannot stop tile animation.");
    }
    Debug.Log("Boss entered Destruction phase");
    destructionTimer = destructionDuration;
}
```

## TransitionToPhase3LArmSmash()
```C#
void TransitionToPhase3LArmSmash()
{
    currentState = BossState.Phase3_Arm1Smash;
    Debug.Log("Boss entered Phase 3.1");
}
```

## TransitionToPhase3RArmSmash()
```C#
void TransitionToPhase3RArmSmash()
{
    currentState = BossState.Phase3_Arm2Smash;
    Debug.Log("Boss entered Phase 3.2");
}
```

## TransitionToPhase3HeadSmash()
```C#
void TransitionToPhase3HeadSmash()
{
    currentState = BossState.Phase3_HeadSmash;
    Debug.Log("Boss entered Phase 3.3");
}
```

## TransitionToDefeated()
```C#
void TransitionToDefeated()
{
    currentState = BossState.Defeated;
    Debug.Log("Boss defeated");

    if (bossStateText != null)
    {
        bossStateText.text = "Boss state: Defeated";
    }

    DialogueController dialogueController = GameObject.Find("DialogueEnd").GetComponent<DialogueController>();

    if (dialogueController != null)
    {
        dialogueController.StartDialogueFromScript();
    }
    else
    {
        Debug.LogError("DialogueController not found. Cannot start dialogue for defeated state.");
    }

    if (currentHealth <= targetHit3Threshold)
    {
        Destroy(this.gameObject);
    }
    playerMovement.yLocked = true;
    playerMovement.xLocked = false;
}
```

## Future Expansion
N/A


## Full Code Reference
```C#
using TMPro;
using UnityEngine;

public enum BossState
{
    Patrolling,
    Transformation,
    Phase1_Bomberman,
    Phase1_Confused,
    Phase2,
    Destruction,
    Phase3_Arm1Smash,
    Phase3_Arm2Smash,
    Phase3_HeadSmash,
    Defeated
}

public class BossController : MonoBehaviour
{
    #region Variables

    public BossState currentState = BossState.Patrolling;

    [Header("Health Settings")]
    [SerializeField] private int maxHealth = 120;
    [SerializeField] private int currentHealth;

    [Header("Thresholds")]
    [SerializeField] private int transformThreshold = 100;
    [SerializeField] private int phase2Threshold = 80;
    [SerializeField] private int phase3Threshold = 60;
    [SerializeField] private int targetHit1Threshold = 40;
    [SerializeField] private int targetHit2Threshold = 20;
    [SerializeField] private int targetHit3Threshold = 0;

    [Header("Damage Settings")]
    [SerializeField] private int waterDamage = 20;

    [Header("Timers")]
    [SerializeField] private int destructionDuration = 5;
    [SerializeField] private int transformDuration = 5;
    private float destructionTimer;

    [Header("Debug")]
    public TextMeshProUGUI bossStateText;

    [Header("Boss Models")]
    public GameObject patrollingBossModel;
    public GameObject transformationBossModel;


    private TileManager tileManager;
    private GridBasedMovement1 playerMovement;
    private FloorDetector floorDetector;
    private Animator bossAnimator;

    #endregion

    #region Unity Callbacks

    void Start()
    {
        currentHealth = maxHealth;
        bossAnimator = GetComponent<Animator>();
        tileManager = FindObjectOfType<TileManager>();
        if (tileManager == null)
        {
            Debug.LogError("TileManager not found in the scene. Boss behaviour may not work correctly.");
        }
        playerMovement = FindObjectOfType<GridBasedMovement1>();
        floorDetector = FindObjectOfType<FloorDetector>();
    }

    void Update()
    {
        HandleStateSwitchInput();
        HandleStateLogic();

        if (bossStateText != null)
        {
            bossStateText.text = "Boss State: " + currentState.ToString();
        }
    }

    #endregion

    #region State Handling
    void HandleStateLogic()
    { 
        switch (currentState)
        {
            case BossState.Patrolling:
                bossAnimator.SetBool("isIdle", true);
                bossAnimator.SetBool("isSearching", false);
                if (currentHealth <= transformThreshold)
                {
                    TransitionToTransformation();
                }
                break;
            case BossState.Transformation:
                DialogueController startDialogueController = GameObject.Find("DialogueStart").GetComponent<DialogueController>();
                if (startDialogueController != null && startDialogueController.dialogueEnded)
                {
                    TransitionToPhase1Bomberman();
                }
                break;
            case BossState.Phase1_Bomberman:
                bossAnimator.SetBool("isIdle", true); //change to correct anim & parameter when available
                bossAnimator.SetBool("isSearching", false);
                if (!floorDetector.isOnFloor3)
                {
                    TransitionToPhase1Confused();
                }
                break;

            case BossState.Phase1_Confused:
                bossAnimator.SetBool("isIdle", false);
                bossAnimator.SetBool("isSearching", true);
                if (currentHealth <= phase2Threshold)
                {
                    TransitionToPhase2();
                }
                else if (floorDetector.isOnFloor3 && currentHealth > phase2Threshold)
                {
                    currentState = BossState.Phase1_Bomberman;
                    Debug.Log("Returned to Floor 3 before Phase 2 threshold. Back to Phase1_Bomberman state");
                }

                break;
            case BossState.Phase2:
                bossAnimator.SetBool("isIdle", true); 
                bossAnimator.SetBool("isSearching", false);
                if (currentHealth <= phase3Threshold)
                {
                    TransitionToDestruction();
                }
                break;
            case BossState.Destruction:
                destructionTimer -= Time.deltaTime;
                if (destructionTimer <= 0f)
                {
                    TransitionToPhase3LArmSmash();
                }
                break;
            case BossState.Phase3_Arm1Smash:
                if (currentHealth <= targetHit1Threshold)
                {
                    TransitionToPhase3RArmSmash();
                }
                break;
            case BossState.Phase3_Arm2Smash:
                if (currentHealth <= targetHit2Threshold)
                {
                    TransitionToPhase3HeadSmash();
                }
                break;
            case BossState.Phase3_HeadSmash:
                if (currentHealth <= 0)
                {
                    TransitionToDefeated();
                }
                break;
            case BossState.Defeated:

                break;
        }
    }

    void HandleStateSwitchInput()
    {
        playerMovement.xLocked = false;
        playerMovement.yLocked = false;
        
        if (Input.GetKeyDown(KeyCode.Alpha1) && currentState != BossState.Patrolling)
        {
            bossAnimator.SetBool("isIdle", true);
            bossAnimator.SetBool("isSearching", false);
            currentState = BossState.Patrolling;
            currentHealth = 120;
            Debug.Log("Switched to Patrolling state");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha2) && currentState != BossState.Transformation)
        {
            currentState = BossState.Transformation;
            currentHealth = 100;
            Debug.Log("Switched to Transformation state");
            TransitionToTransformation();
        }
        else if (Input.GetKeyDown(KeyCode.Alpha3) && currentState != BossState.Phase1_Bomberman)
        {
            bossAnimator.SetBool("isIdle", true);
            bossAnimator.SetBool("isSearching", false);
            currentState = BossState.Phase1_Bomberman;
            currentHealth = 100;
            Debug.Log("Switched to Phase 1 Bomberman state");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha4) && currentState != BossState.Phase1_Confused)
        {
            bossAnimator.SetBool("isIdle", false);
            bossAnimator.SetBool("isSearching", true);
            currentState = BossState.Phase1_Confused;
            currentHealth = 100;
            Debug.Log("Switched to Phase 1 Confused state");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha5) && currentState != BossState.Phase2)
        {
            bossAnimator.SetBool("isIdle", true);
            bossAnimator.SetBool("isSearching", false);
            currentState = BossState.Phase2;
            currentHealth = 80;
            Debug.Log("Switched to Phase 2 state");
            if (tileManager != null)
            {
                tileManager.StartAnimating();
            }
            else
            {
                Debug.LogError("TileManager reference is null. Boss cannot start tile animation.");
            }
        }
        else if (Input.GetKeyDown(KeyCode.Alpha6) && currentState != BossState.Destruction)
        {
            currentState = BossState.Destruction;
            currentHealth = 60;
            Debug.Log("Switched to Destruction state");
            if (tileManager != null)
            {
                tileManager.StopAnimating();
            }
            else
            {
                Debug.LogError("TileManager reference is null. Boss cannot stop tile animation.");
            }
            destructionTimer = destructionDuration;
        }
        else if (Input.GetKeyDown(KeyCode.Alpha7) && currentState != BossState.Phase3_Arm1Smash)
        {
            currentState = BossState.Phase3_Arm1Smash;
            currentHealth = 60;
            Debug.Log("Switched to Phase 3 Arm 1 Smash state");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha8) && currentState != BossState.Phase3_Arm2Smash)
        {
            currentState = BossState.Phase3_Arm2Smash;
            currentHealth = 40;
            Debug.Log("Switched to Phase 3 Arm 2 Smash state");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha9) && currentState != BossState.Phase3_HeadSmash)
        {
            currentState = BossState.Phase3_HeadSmash;
            currentHealth = 20;
            Debug.Log("Switched to Phase 3 Head Smash state");
        }
        else if (Input.GetKeyDown(KeyCode.Alpha0) && currentState != BossState.Defeated)
        {
            currentState = BossState.Defeated;
            TransitionToDefeated();
            currentHealth = 0;
            Debug.Log("Switched to Defeated state");
        }
        
        if (currentState == BossState.Transformation)
        {
            playerMovement.yLocked = true;
            playerMovement.xLocked = true;
        }
        else if (currentState == BossState.Patrolling || currentState == BossState.Defeated)
        {
            playerMovement.yLocked = true;
            playerMovement.xLocked = false;
        }
    }

    #endregion

    #region Damage Handling

    public void DamageBoss(int damage)
    {
        if (currentState == BossState.Destruction || currentState == BossState.Transformation)
        {
            Debug.Log("Boss is in Destruction or Transformation phase. Cannot take damage.");
            return;
        }

        currentHealth -= damage;
        Debug.Log("Boss took " + damage + " damage. Current health: " + currentHealth);

        if (currentState == BossState.Phase2 && currentHealth <= 0)
        {
            TransitionToDestruction();
        }
        else if (currentHealth <= 0)
        {
            TransitionToDefeated();
        }
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Water"))
        {
            DamageBoss(waterDamage);
            Destroy(other.gameObject); 
        }
        
    }
    #endregion

    #region State Transitions
    void TransitionToTransformation()
    {
        currentState = BossState.Transformation;
        DialogueController dialogueController = GameObject.Find("DialogueStart").GetComponent<DialogueController>();

        if (dialogueController != null)
        {
            dialogueController.StartDialogueFromScript();
        }
        else
        {
            Debug.LogError("DialogueController not found. Cannot start dialogue for transformation.");
        }

        Debug.Log("Boss entered Transformation phase");

        if (patrollingBossModel != null)
        {
            patrollingBossModel.SetActive(false);
        }

        if (transformationBossModel != null)
        {
            transformationBossModel.SetActive(true);
        }

    }

    void TransitionToPhase1Bomberman()
    {
        currentState = BossState.Phase1_Bomberman;
        playerMovement.xLocked = false;
        playerMovement.yLocked = false;

        bossAnimator.SetBool("isIdle", true);
        bossAnimator.SetBool("isSearching", false);

        Debug.Log("Boss entered Phase 1 Part 1");
    }

    void TransitionToPhase1Confused()
    {
        currentState = BossState.Phase1_Confused;
        bossAnimator.SetBool("isIdle", false);
        bossAnimator.SetBool("isSearching", true);
        Debug.Log("Boss entered Phase 1 Part 2");
    }

    void TransitionToPhase2()
    {
        currentState = BossState.Phase2;

        bossAnimator.SetBool("isIdle", true);
        bossAnimator.SetBool("isSearching", false);

        Debug.Log("Boss entered Phase 2");
        if (tileManager != null)
        {
            tileManager.StartAnimating();
        }
        else
        {
            Debug.LogError("TileManager reference is null. Boss cannot start tile animation.");
        }
    }

    void TransitionToDestruction()
    {
        currentState = BossState.Destruction;
        if (tileManager != null)
        {
            tileManager.StopAnimating();
        }
        else
        {
            Debug.LogError("TileManager reference is null. Boss cannot stop tile animation.");
        }
        Debug.Log("Boss entered Destruction phase");
        destructionTimer = destructionDuration;
    }

    void TransitionToPhase3LArmSmash()
    {
        currentState = BossState.Phase3_Arm1Smash;
        Debug.Log("Boss entered Phase 3.1");
    }

    void TransitionToPhase3RArmSmash()
    {
        currentState = BossState.Phase3_Arm2Smash;
        Debug.Log("Boss entered Phase 3.2");
    }

    void TransitionToPhase3HeadSmash()
    {
        currentState = BossState.Phase3_HeadSmash;
        Debug.Log("Boss entered Phase 3.3");
    }

    void TransitionToDefeated()
    {
        currentState = BossState.Defeated;
        Debug.Log("Boss defeated");

        if (bossStateText != null)
        {
            bossStateText.text = "Boss state: Defeated";
        }

        DialogueController dialogueController = GameObject.Find("DialogueEnd").GetComponent<DialogueController>();

        if (dialogueController != null)
        {
            dialogueController.StartDialogueFromScript();
        }
        else
        {
            Debug.LogError("DialogueController not found. Cannot start dialogue for defeated state.");
        }

        if (currentHealth <= targetHit3Threshold)
        {
            Destroy(this.gameObject);
        }
        playerMovement.yLocked = true;
        playerMovement.xLocked = false;
    }


    #endregion
}


```
