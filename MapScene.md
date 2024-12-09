### constructor(map,[options])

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
