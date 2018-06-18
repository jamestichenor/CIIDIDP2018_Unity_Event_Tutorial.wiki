````Tutorial on physics events in Unity.

One of the unique aspects of working in Unity is that it has a built in physics engine. Leaning to think through this engine will allow you to build more in Unity. Today we are just going to quickly go over the physics event system and how it connects with code we can integrate it with what have learned so far.

Outline:
### build initial elements the egg and the floor
to the scene add a sphere and a box (GameObject -> 3DObject ->Sphere , GameObject -> 3DObject ->Cube)
move the sphere to be floating above the box but still in the camera view 
(I just eyeballed it clicking and dragging with the objects and using Move command on the interface)

### elongate the sphere to an egg shape 
elongate the box to to a floor shape and rename them both. (I just eyeballed it clicking and dragging with the objects and using Move command on the interface)

- add physics to egg and floor.. turn off movement on floor.

### Make a Collision Events Script on the Egg object
to this script we will add 3 methods:

`using System.Collections;`
`using System.Collections.Generic;`
`using UnityEngine;`

`public class CollisionEvents : MonoBehaviour {`

	`void OnCollisionEnter(Collision collision){`
		`Debug.Log("colliion started");`
	`}`

	`void OnCollisionStay (Collision collision){`
		`Debug.Log("Stay occuring..");`
	`}`

	`void OnCollisionExit (Collision collision)`
	`{`
		`Debug.Log("Exit called...");`
	`}`

	
	`// Use this for initialization`
	`void Start () {`
		
	`}`
	
	`// Update is called once per frame`
	`void Update () {	`
	`}`
`}`

- add extra box
- create cloning script.

-end
