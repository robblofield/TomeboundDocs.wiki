# Gameplay.DialogueController
###### Author: Shahrzad Beevis
###### Last Updated: 14/05/2024
## Overview
*A script controlling the sequencing and use of dialogue.*

## Dependencies
N/A

## Contents
* Use case
* Breakdown of code
  * Using Statements
  * Class Declaration
  * Variables
  * Method/Awake()
  * Method/OnEnable()
  * Method/OnDisable()
  * Method/HandleDialogueInteraction(InputAction.CallbackContext context)
  * Method/IEnumerator LerpFocalLengthAndContrast(float targetFocalValue, float targetContrastValue)
  * Method/NextSentence()
  * Method/IEnumerator EndDialogueCoroutine()
  * Method/EndDialogue()
  * Method/IEnumerator DeactivateBackgroundWithDelay()
  * Method/IEnumerator WriteSentence()
  * Method/DisplayFullSentence()
  * Method/SetSpeakerBackground(int speaker)
  * Method/UpdateSpeakerText(int speaker)
  * Method/IEnumerator StartDialogueAfterDelay(float delay)
  * Method/DeactivateGameObject()
* Future Expansion
* Full Code Reference

## Use case
The script can be used whenever dialogue cutscenes are required in game, and can be adapted to a varying number of speakers.

## Breakdown of Code
## Using Statements
```C#
using UnityEngine;
using System.Collections;
using TMPro;
using UnityEngine.Rendering.Universal;
using UnityEngine.Rendering;
using UnityEngine.InputSystem;
```
## Class Declaration
```C#
public class DialogueController : MonoBehaviour
```
## Variables
```C#
 public TextMeshProUGUI Speaker1Text;
 public TextMeshProUGUI Speaker2Text;
 public GameObject Speaker1Background;
 public GameObject Speaker2Background;
 public Animator Speaker1Animator;
 public Animator Speaker2Animator;

 [TextArea(3, 10)]
 public string[] Sentences;
 public int[] Speakers;
 private int Index = 0;
 public float DialogueSpeed;
 public float EnterExitDelay = 1f;
 public bool dialogueCalled = false;
 private bool dialogueStarted = false;
 public bool dialogueEnded = false;

 private Coroutine typingCoroutine;

 public Volume volume;
 private DepthOfField depthOfField;
 private ColorAdjustments colorAdjustments;

 private GridBasedMovement1 playerMovement;

 public float startingFocalLength = 167f;
 public float targetFocalLength = 300f;

 public float startingContrast = 0f;
 public float targetContrast = 60f;
 public float lerpSpeed = 1f;

 private PlayerInputActions playerActions;

```
**public TextMeshProUGUI Speaker1Text & public TextMeshProUGUI Speaker2Text:**

These variables hold references to the TextMeshPro components responsible for displaying text attributed to Speaker 1 and Speaker 2.

**public Animator Speaker1Animator & public Animator Speaker2Animator:**

Represents the background GameObjects associated with Speaker 1 and Speaker 2's dialogues.

**public GameObject Speaker1Background & public GameObject Speaker2Background:**

These variable reference the Animator components controlling animations for Speaker 1 and Speaker 2's dialogues.

**[TextArea(3, 10)] public string[] Sentences:**

An array holding the sentences of the dialogue. The TextArea attribute specifies the minimum and maximum lines for the text area when viewed in the Unity editor.

**public int[] Speakers:**

An array indicating which speaker (0 for Speaker 1, 1 for Speaker 2) delivers each sentence.

**private int Index = 0:**

Tracks the index of the current sentence being displayed in the dialogue.

**public float DialogueSpeed:**

Determines the speed at which characters are displayed during the dialogue.

**public float EnterExitDelay = 1f:**

Specifies the delay (in seconds) between entering and exiting animations for each sentence.

**public float EnterExitDelay = 1f:**

Specifies the delay (in seconds) between entering and exiting animations for each sentence.

**public bool dialogueCalled = false:**

Indicates whether the dialogue has been initiated externally.

**private bool dialogueStarted = false:**

Tracks whether the dialogue display process has started.

**public bool dialogueEnded = false:**

Indicates whether the dialogue has reached its conclusion.

**private Coroutine typingCoroutine:**

Holds a reference to the coroutine responsible for typing out the current sentence.

**public Volume volume:**

Reference to the Volume component used to apply post-processing effects.

**private DepthOfField depthOfField:**

Reference to the DepthOfField post-processing effect within the Volume component.

## Awake()
```C#
private void Awake()
{
    playerActions = new PlayerInputActions();
    playerActions.Player.ObjectInteraction.performed += ctx => HandleDialogueInteraction(ctx);
}
```
Explain

## OnEnable()
```C#
private void OnEnable()
{
    playerActions.Player.Enable();
}
```
## OnDisable()
```C#
private void OnDisable()
{
    playerActions.Player.Disable();
}

```
Explain

## Start()
```C#
 private void Start()
 {
     volume.profile.TryGet(out depthOfField);
     volume.profile.TryGet(out colorAdjustments);
     playerMovement = FindObjectOfType<GridBasedMovement1>();
 }
```
## HandleDialogueInteraction(InputAction.CallbackContext context)
```C#
  private void HandleDialogueInteraction(InputAction.CallbackContext context)
  {
      if (dialogueStarted && dialogueCalled)
      {
          if (typingCoroutine != null)
          {
              StopCoroutine(typingCoroutine);
              DisplayFullSentence();
          }
          else
          {
              NextSentence();
          }
      }
  }
```
Explain

## StartDialogueFromScript()
```C#
public void StartDialogueFromScript()
{
    Debug.Log("StartDialogueFromScript() called.");
    dialogueCalled = true;

    if (typingCoroutine != null)
    {
        StopCoroutine(typingCoroutine);
        DisplayFullSentence();
    }
    else
    {
        NextSentence();
    }

    dialogueStarted = true;

    playerMovement.xLocked = true;
    playerMovement.yLocked = true;

```
## IEnumerator LerpFocalLengthAndContrast(float targetFocalValue, float targetContrastValue)
```C#
private IEnumerator LerpFocalLengthAndContrast(float targetFocalValue, float targetContrastValue)
{
    float startFocalValue = depthOfField.focalLength.value;
    float startContrastValue = colorAdjustments.contrast.value;
    float elapsedTime = 0f;

    while (elapsedTime < lerpSpeed)
    {
        float t = elapsedTime / lerpSpeed;
        depthOfField.focalLength.value = Mathf.Lerp(startFocalValue, targetFocalValue, t);
        colorAdjustments.contrast.value = Mathf.Lerp(startContrastValue, targetContrastValue, t);

        elapsedTime += Time.deltaTime;
        yield return null;
    }

    depthOfField.focalLength.value = targetFocalValue;
    colorAdjustments.contrast.value = targetContrastValue;
}
```
Explain

## NextSentence()
```C#
   private void NextSentence()
   {
       if (Index < Sentences.Length)
       {
           UpdateSpeakerText(Speakers[Index]);
           typingCoroutine = StartCoroutine(WriteSentence());
       }
       else
       {
           EndDialogue();
           StartCoroutine(EndDialogueCoroutine());
       }
   }

```
## IEnumerator EndDialogueCoroutine()
```C#
private IEnumerator EndDialogueCoroutine()
{
    StartCoroutine(LerpFocalLengthAndContrast(startingFocalLength, startingContrast));
    yield return new WaitForSeconds(lerpSpeed);
    DeactivateGameObject();
}
```
Explain

## EndDialogue()
```C#
private void EndDialogue()
{
    if (Index < Sentences.Length)
    {
        StartCoroutine(DeactivateBackgroundWithDelay());
    }
    else
    {
        dialogueEnded = true;
        Speaker1Background.SetActive(false);
        Speaker2Background.SetActive(false);
        Speaker1Text.text = "";
        Speaker2Text.text = "";

    }
}
```
## IEnumerator DeactivateBackgroundWithDelay()
```C#
private IEnumerator DeactivateBackgroundWithDelay()
{
    yield return new WaitForSeconds(EnterExitDelay);
    if (Index < Sentences.Length)
    {
        int currentSpeaker = Speakers[Index];
        if (currentSpeaker == 0)
            Speaker1Animator.SetTrigger("Exit");
        else
            Speaker2Animator.SetTrigger("Exit");
        Speaker1Background.SetActive(false);
        Speaker2Background.SetActive(false);
        Index++;
    }
}
```
Explain

## IEnumerator WriteSentence()
```C#
private IEnumerator WriteSentence()
{
    int currentSpeaker = Speakers[Index];
    SetSpeakerBackground(currentSpeaker);
    if (currentSpeaker == 0)
        Speaker1Animator.SetTrigger("Enter");
    else
        Speaker2Animator.SetTrigger("Enter");
    yield return new WaitForSeconds(EnterExitDelay);
    TextMeshProUGUI currentText = currentSpeaker == 0 ? Speaker1Text : Speaker2Text;

    currentText.text = "";

    string sentence = Sentences[Index];
    foreach (char c in sentence)
    {
        currentText.text += c;
        yield return new WaitForSeconds(DialogueSpeed);
    }
    DisplayFullSentence();
}
```
## DisplayFullSentence()
```C#
 private void DisplayFullSentence()
 {
     int currentSpeaker = Speakers[Index];
     TextMeshProUGUI currentText = currentSpeaker == 0 ? Speaker1Text : Speaker2Text;
     currentText.text = Sentences[Index];
     Index++;
     typingCoroutine = null;
 }
```
Explain

## SetSpeakerBackground(int speaker)
```C#
private void SetSpeakerBackground(int speaker)
{
    if (speaker == 0)
    {
        Speaker1Background.SetActive(true);
        Speaker2Background.SetActive(false);
    }
    else
    {
        Speaker1Background.SetActive(false);
        Speaker2Background.SetActive(true);
    }
}
```
## UpdateSpeakerText(int speaker)
```C#
  private void UpdateSpeakerText(int speaker)
  {
      if (speaker == 0)
      {
          Speaker2Text.text = "";
          Speaker2Background.SetActive(false);
      }
      else
      {
          Speaker1Text.text = "";
          Speaker1Background.SetActive(false);
      }
  }
```
Explain

## IEnumerator StartDialogueAfterDelay(float delay)
```C#
private IEnumerator StartDialogueAfterDelay(float delay)
{
    yield return new WaitForSeconds(delay);
    NextSentence();
}

```
## DeactivateGameObject()
```C#
private void DeactivateGameObject()
{
    gameObject.SetActive(false);
}
```
Explain




Method explanation

## Future Expansion
N/A


## Full Code Reference
```C#
using UnityEngine;
using System.Collections;
using TMPro;
using UnityEngine.Rendering.Universal;
using UnityEngine.Rendering;
using UnityEngine.InputSystem;

public class DialogueController : MonoBehaviour
{
    public TextMeshProUGUI Speaker1Text;
    public TextMeshProUGUI Speaker2Text;
    public GameObject Speaker1Background;
    public GameObject Speaker2Background;
    public Animator Speaker1Animator;
    public Animator Speaker2Animator;

    [TextArea(3, 10)]
    public string[] Sentences;
    public int[] Speakers;
    private int Index = 0;
    public float DialogueSpeed;
    public float EnterExitDelay = 1f;
    public bool dialogueCalled = false;
    private bool dialogueStarted = false;
    public bool dialogueEnded = false;

    private Coroutine typingCoroutine;

    public Volume volume;
    private DepthOfField depthOfField;
    private ColorAdjustments colorAdjustments;

    private GridBasedMovement1 playerMovement;

    public float startingFocalLength = 167f;
    public float targetFocalLength = 300f;

    public float startingContrast = 0f;
    public float targetContrast = 60f;
    public float lerpSpeed = 1f;

    private PlayerInputActions playerActions;

    private void Awake()
    {
        playerActions = new PlayerInputActions();
        playerActions.Player.ObjectInteraction.performed += ctx => HandleDialogueInteraction(ctx);
    }

    private void OnEnable()
    {
        playerActions.Player.Enable();
    }

    private void OnDisable()
    {
        playerActions.Player.Disable();
    }

    private void Start()
    {
        volume.profile.TryGet(out depthOfField);
        volume.profile.TryGet(out colorAdjustments);
        playerMovement = FindObjectOfType<GridBasedMovement1>();
    }

    private void HandleDialogueInteraction(InputAction.CallbackContext context)
    {
        if (dialogueStarted && dialogueCalled)
        {
            if (typingCoroutine != null)
            {
                StopCoroutine(typingCoroutine);
                DisplayFullSentence();
            }
            else
            {
                NextSentence();
            }
        }
    }

    public void StartDialogueFromScript()
    {
        Debug.Log("StartDialogueFromScript() called.");
        dialogueCalled = true;

        if (typingCoroutine != null)
        {
            StopCoroutine(typingCoroutine);
            DisplayFullSentence();
        }
        else
        {
            NextSentence();
        }

        dialogueStarted = true;

        playerMovement.xLocked = true;
        playerMovement.yLocked = true;

        StartCoroutine(LerpFocalLengthAndContrast(targetFocalLength, targetContrast));
    }

    private IEnumerator LerpFocalLengthAndContrast(float targetFocalValue, float targetContrastValue)
    {
        float startFocalValue = depthOfField.focalLength.value;
        float startContrastValue = colorAdjustments.contrast.value;
        float elapsedTime = 0f;

        while (elapsedTime < lerpSpeed)
        {
            float t = elapsedTime / lerpSpeed;
            depthOfField.focalLength.value = Mathf.Lerp(startFocalValue, targetFocalValue, t);
            colorAdjustments.contrast.value = Mathf.Lerp(startContrastValue, targetContrastValue, t);

            elapsedTime += Time.deltaTime;
            yield return null;
        }

        depthOfField.focalLength.value = targetFocalValue;
        colorAdjustments.contrast.value = targetContrastValue;
    }

    private void NextSentence()
    {
        if (Index < Sentences.Length)
        {
            UpdateSpeakerText(Speakers[Index]);
            typingCoroutine = StartCoroutine(WriteSentence());
        }
        else
        {
            EndDialogue();
            StartCoroutine(EndDialogueCoroutine());
        }
    }

    private IEnumerator EndDialogueCoroutine()
    {
        StartCoroutine(LerpFocalLengthAndContrast(startingFocalLength, startingContrast));
        yield return new WaitForSeconds(lerpSpeed);
        DeactivateGameObject();
    }

    private void EndDialogue()
    {
        if (Index < Sentences.Length)
        {
            StartCoroutine(DeactivateBackgroundWithDelay());
        }
        else
        {
            dialogueEnded = true;
            Speaker1Background.SetActive(false);
            Speaker2Background.SetActive(false);
            Speaker1Text.text = "";
            Speaker2Text.text = "";

        }
    }

    private IEnumerator DeactivateBackgroundWithDelay()
    {
        yield return new WaitForSeconds(EnterExitDelay);
        if (Index < Sentences.Length)
        {
            int currentSpeaker = Speakers[Index];
            if (currentSpeaker == 0)
                Speaker1Animator.SetTrigger("Exit");
            else
                Speaker2Animator.SetTrigger("Exit");
            Speaker1Background.SetActive(false);
            Speaker2Background.SetActive(false);
            Index++;
        }
    }

    private IEnumerator WriteSentence()
    {
        int currentSpeaker = Speakers[Index];
        SetSpeakerBackground(currentSpeaker);
        if (currentSpeaker == 0)
            Speaker1Animator.SetTrigger("Enter");
        else
            Speaker2Animator.SetTrigger("Enter");
        yield return new WaitForSeconds(EnterExitDelay);
        TextMeshProUGUI currentText = currentSpeaker == 0 ? Speaker1Text : Speaker2Text;

        currentText.text = "";

        string sentence = Sentences[Index];
        foreach (char c in sentence)
        {
            currentText.text += c;
            yield return new WaitForSeconds(DialogueSpeed);
        }
        DisplayFullSentence();
    }

    private void DisplayFullSentence()
    {
        int currentSpeaker = Speakers[Index];
        TextMeshProUGUI currentText = currentSpeaker == 0 ? Speaker1Text : Speaker2Text;
        currentText.text = Sentences[Index];
        Index++;
        typingCoroutine = null;
    }

    private void SetSpeakerBackground(int speaker)
    {
        if (speaker == 0)
        {
            Speaker1Background.SetActive(true);
            Speaker2Background.SetActive(false);
        }
        else
        {
            Speaker1Background.SetActive(false);
            Speaker2Background.SetActive(true);
        }
    }

    private void UpdateSpeakerText(int speaker)
    {
        if (speaker == 0)
        {
            Speaker2Text.text = "";
            Speaker2Background.SetActive(false);
        }
        else
        {
            Speaker1Text.text = "";
            Speaker1Background.SetActive(false);
        }
    }

    private IEnumerator StartDialogueAfterDelay(float delay)
    {
        yield return new WaitForSeconds(delay);
        NextSentence();
    }

    private void DeactivateGameObject()
    {
        gameObject.SetActive(false);
    }
}


```
