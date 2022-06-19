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

If the camera is created, it still needs to be added to the scene using the example before:
```
scene.add(camera)
```

### Renderer
It's nice that we have a scene with a camera in it, but it still needs to be rendered into HTML. For this we need to create a renderer:
```
const renderer = new THREE.WebGLRenderer();
```

To make the 3D object smoother you can add a setting called `antialias`. Then the renderer would look like this:
```
const renderer = new THREE.WebGLRenderer({
    antialias: true
});
```

To give the 3D object a transparent background so it looks like a loose object in a HTML page you can add the setting `alpha` like so:
```
renderer = new THREE.WebGLRenderer({
    antialias: true,
    alpha: true
});
```

Now the render should be designated to the wanted DOM element. For this example I'll use the body:
```
document.body.appendChild(renderer.domElement);
```

### 3D Object
Now we have the basic setup. It is time to create the 3D object. For this example I'll create a cube:
```
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
```
You can see that there are multiple values in the BoxGeometry. These values decide the size of the cube.

We can also select a material from which the cube will be made:
```
const material = new THREE.MeshBasicMaterial( {color: 0x00ff00} );
```
Now lets combine these two:
```
const cube = new THREE.Mesh( geometry, material );
```
Finally lets add it to the scene:
```
scene.add(cube)
```

### Animation Frames
The last thing that needs to be done is creating an animation frame rate in which you render the scene:
```
function animate() {
  requestAnimationFrame(animate)

  renderer.render(scene)
}

animate()
```

### Adding controls
Do you want to be able to change the camera position on mouse/touch events? Then there is another library in combination with Three.js that gives you the opportunity to do this:
```
import { OrbitControls } from 'https://cdn.jsdelivr.net/npm/three@0.121.1/examples/jsm/controls/OrbitControls.js'

const controls = new OrbitControls(camera, renderer.domElement);
```

### Responsiveness
The 3D object is responsive, but only if you reload the page. There is a small event that can fix this:
```
function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
}

window.addEventListener('resize', onWindowResize, false);
```

### GLTFLoader
If you already have a 3D model from a program like Blender, you can export it as a GLTF file and import it into your scene. For this you need another library:
```
import { GLTFLoader } from "https://cdn.jsdelivr.net/npm/three@0.121.1/examples/jsm/loaders/GLTFLoader.js";
```
To add the 3D object you can use:
```
const loader = new GLTFLoader();

    loader.load('example.gltf', gltf => {
        scene.add(gltf.scene);
    }, xhr => {
        console.log(xhr.loaded / xhr.total * 100 + '% loaded');
    }, error => {
        console.log(error);
    });
```

As you can see, there is a lot to learn and know about Three.js to be able to properly use it. The things I showed in this article is the basics of Three.js.

## Sources
- https://www.youtube.com/watch?v=8jP4xpga6yY
- https://threejs.org/docs/index.html#manual/en/introduction/Creating-a-scene





