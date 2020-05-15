# Triggers:

## Two Triggers interacting not physically

Kinematic Rigidbody Trigger Collider should trigger each other. So if you set up both collider to

- have a Rigidbody component

- Kinematic flag to true

- Trigger to true

then the OnTriggerEnter function should be called on both colliders without any physical effect on the real positions.

https://answers.unity.com/questions/833570/can-a-trigger-oppose-to-a-collider-trigger-another.html
