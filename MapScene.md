# constructor(map,[options])

- params
  - `{Map} map ` : map instance
  - `{Object} options ` : config

```js

// config
{
    scene: null, //THREE.Scene，if not passed in, the default scene will be used
    camera:null, //THREE.Camera, if not passed in, the default camera will be used
    renderer: null, //THREE.WebGLRenderer if not passed in, the default renderer will be used
    preserveDrawingBuffer: false,
    renderLoop: (ins) =>{} //Frame animation rendering function, if not passed in, the default function will be used，the params is an instance for MapScene
}

```

# properties

- `{Map} map` **_readonly_**
- `{HtmlElement} canvas` **_readonly_**
- `{THREE.Scene} scene` **_readonly_**
- `{THREE.Camera} camera` **_readonly_**
- `{THREE.WebGLRenderer} renderer` **_readonly_**
- `{THREE.Group} world` **_readonly_** 3D object container, all created 3D objects except lights need to be added to this container to ensure correct rendering