# Learning about Three.js

Something I really like is 3D. Creating things in 3D using CSS is hard and takes a lot of your time. Luckily there is something called `Three.js`. This is a library that gives you the opportunity to create, load and control 3D models. Three.js can only be used client side.  

## How to implement Three.js
It is actually very easy to start with Three.js. You could use Node.js to install Three.js. What I like to use is an online library from a [CDN (Content Delivery Network)](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/).

You start with creating some basic files, like an index.html, style.css and script.js. In your index.html refer your script.js as a module like so:
```
<script type="module" src="scripts/script.js"></script>
```

In your script.js you simply import Three.js:
```
import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.121.1/build/three.module.js"
```

That's it... you are now ready to use Three.js. The hard part is getting started with the library. There are a lot of different functions and terms you need to get used to. Luckily Three.js got there own website with a very detailed explanation of every element there is to know:

[https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene](https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene)

## Getting started
There is always a basics in Three.js. There needs to be a scene, a camera, a renderer and a shape.

### Scene
The scene of the 3D object is the environment in which the 3D object exists. In this scene, there will be a camera, a renderer and a shape.
A lot of terms you have to use are kind of obvious. In this case you have to make a new scene:
```
const scene = new THREE.Scene()
```
Now that you created a scene, you are able to add things to this scene using the variable (in this case `scene`) following `.add()`. Within the brackets you can place whatever you want to add. For example:
```
scene.add(camera)
```

### Camera
A 3D object needs a perspective from which the object is viewed. This is called the camera. Using the camera you can manipulate the perspective of the object. So lets create a camera:
```
const camera = new camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
```
Now this is getting a little bit more complicated. What on earth are all these values between the brackets?!
These are the settings of the camera. You can set them however you want, but this is the standard. To give you a little bit more context I will show you the constructor:
```
PerspectiveCamera( fov : Number, aspect : Number, near : Number, far : Number )

fov — Camera frustum vertical field of view.
aspect — Camera frustum aspect ratio.
near — Camera frustum near plane.
far — Camera frustum far plane.
``` 

_It could be smart to make the aspect ratio responsive using window.innerWidth / window.innerHeight._



