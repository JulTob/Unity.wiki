We want the character to jump as we press the spacebar. 

We have to use the input function in the Update procedure. 
  
```Cs
void Update(){
  if(Input.GetKeyDown (KeyCode.Space)){
    (...)
  )
}
```

Once the spacebar is pressed a force up in the object. We can do so by the **Rigidbody2D** object type. 
(...
```Cs
Rigidbody2D myRb = GetComponent<Rigidbody2D> ();
(...)
```
...)

Now we can add an upward force to the Rigidbody2D after we defined myRb, but before we do that, we should set the velocity of our player to zero.
We do this using Vector2, which is a pair of numbers, one represents an horizontal value, and the other the vertical value.

```Cs
myRb.velocity = new Vector2 (0, 0)
```
To Add an upward force in the y-axis
```Cs
myRb.AddForce(new Vector2(0,300))
```
 Now we save and run the game, the gamer character should jump on command.