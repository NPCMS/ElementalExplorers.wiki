# Overview

The idea was to have two forms of mobility; swinging and grappling. Swinging is when you move in a pendulum-like fashion around an object using circular motion in a 'spiderman fashion'. Grappling is when you move towards an object.

## Implementation

1. The player and object have rigidbody components.
2. Upon grappling or swinging a spring joint is created with the object set as the anchor.
3. Grappling takes precedence over swinging.

### User input

The SteamVR plugin is used to connect the VR Headsets to unity and overrides the in-built Unity input system. Handlers were setup to take the user input and assign a method to run when the input was triggered.

The system registered the followed user actions:

1. Trigger pressed: Execute swinging
2. Trigger release: End swinging
3. A pressed: Execute grappling

```C#

    //define input sources

    [SerializeField] private SteamVR_Input_Sources[] handControllers;
    // define actions

    [SerializeField] private SteamVR_Action_Boolean triggerPull;
    [SerializeField] private SteamVR_Action_Boolean aPressed;

    // define handlers
    public SteamVR_Action_Boolean.StateHandler[] callBacksTriggerPullState = new SteamVR_Action_Boolean.StateHandler[2];
    public SteamVR_Action_Boolean.StateUpHandler[] callBacksTriggerPullStateUp = new SteamVR_Action_Boolean.StateUpHandler[2];
    public SteamVR_Action_Boolean.StateHandler[] callBacksAPressedState = new SteamVR_Action_Boolean.StateHandler[2];

    // ...

    // assign methods to handlers
    void Start()
    {
        for(int i = 0; i < 2; i++)
        {
            callBacksTriggerPullState[i] = StartSwing(i);
            triggerPull[handControllers[i]].onState += callBacksTriggerPullState[i];
            callBacksTriggerPullState[i] = EndSwing(i);
            triggerPull[handControllers[i]].onStateUp += callBacksTriggerPullStateUp[i];
            callBacksAPressed[i] = grappleIn(i);
            aPressed[handControllers[i]].onState += callBacksAPressedState[i];
        }
    }

    // define methods to call
    private SteamVR_Action_Boolean.StateHandler StartGrapple(int i){
        return delegate (SteamVR_Action_Boolean fromAction, SteamVR_Input_Sources fromSource)
        {
            // ...
        };
    }

    private SteamVR_Action_Boolean.StateUpHandler EndGrapple(int i){
        return delegate (SteamVR_Action_Boolean fromAction, SteamVR_Input_Sources fromSource)
        {
            // ...
        };
    }

    private SteamVR_Action_Boolean.StateHandler APressed(int i){
        return delegate (SteamVR_Action_Boolean fromAction, SteamVR_Input_Sources fromSource)
        {
            // ...
        };
    }
```

Index 0 in arrays corresponds to the left hand and index 1 to the right hand.

### swinging

When the trigger is pulled fire a ray cast in the direction the controller is pointed in a spring joint with values that were tuned in serialized fields. A line renderer was enabled so the user can see the path.

When the trigger is released the spring joint is destroyed and line renderer disabled.

### grappling

A VelocityChange force is added to the user in the direction of the user to the object. The size of the force is proportional to a serialized thrust variable. The the user was not already swinging a line renderer is enabled.

If the user is already swinging the spring's minDistance field is reduced proportional to the thrust so that you are 'reeled in'.

## Iteration 1

Our user feedback was that the swinging feels good and the pendulum motion was the desired effect. However the grapple in was not as effective when on the ground. The physics simulation was 'too realistic' and the users were dragged accross the ground at first before getting taken into the air. 

## Iteration 2

## Iteration 3

## Attempts to lower the skills floor and ceiling

### Lock-on

### Aim-assist

### Limiting max speed

