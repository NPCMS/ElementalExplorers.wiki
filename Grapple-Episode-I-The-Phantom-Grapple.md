# overview
Basic player controller with 3 components:
1. basic rigidbody movement
1. grapple (Doom meathook, launches player towards target)
1. swinging (spiderman)

# Todo (non-vr iteration):
1. basic controls (uses a custom XZ drag to sort out friction) ✔
1. grapple
1. swinging
1. particles ✔
1. sounds
1. rope animation ✔
1. grapple model

# implementation details
## Player Object (root which has capsule collider)
- must have Layer set to Ignore Raycast
- player must have capsule collider (used in ground check)
- player is 1.8m (6ft 😎) high
- default GroundedAcceleration is 50
- default XZ Drag is 50

## Rigidbody
- weight is 70kg

## controller
- default grounded move speed is 3 (m/s)
- default grounded acceleration is 50 (N/s)
