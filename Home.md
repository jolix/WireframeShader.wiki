Welcome to the wiki and thank you for purchasing Wireframe Shader DirectX 11!

**Please consider rating the package in your [asset downloads](https://www.assetstore.unity3d.com/en/#!/account/downloads/search=wireframe%20shader%20directx%2011) or leave a review on the [asset page](https://www.assetstore.unity3d.com/#!/content/94741). This will help the growth of this asset.**

For feedback and support: contact [jolixmail@gmail.com](mailto:jolixmail@gmail.com) 
<br>
Latest online documentation: https://github.com/jolix/WireframeShader/wiki

* Not supported on DX9, DX11 9.x (WinPhone), OpenGL ES 2.0/3.0/3.1, Metal. <br>
* Supported on DX11+, OpenGL 3.2+, OpenGL ES 3.1+AEP, PS4/XB1 consoles. <br>

# Getting Started

1. Create a new material and select a Wireframe Shader. 
     
      ![create](http://i.imgur.com/dgcnNCT.png)

2. Apply the material to a Renderer.
3. Adjust the material properties to your liking.

### Unlit
The Unlit shader, as the name suggests, is not affected by lights at all. PBR properties like smoothness, emission and metallic are disabled.

### VR
All Wireframe Shaders support VR, because they are based on Unity's built-in shaders. 
When performance is important, it is recommended to disable the _Glow_ and _Fade_ features.

### Projector
Add a [projector](https://docs.unity3d.com/Manual/class-Projector.html) to your scene. Create a projector material and apply it to the projector. The **Mask** property defines the projector cookie.

![Imgur](http://i.imgur.com/dGxJvNa.png)
