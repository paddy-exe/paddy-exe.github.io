---
title: "Portfolio"
draft: false
description: ""
layout: "simple"
showDate: false
showReadingTime: false
showWordCount: false
---

## Open Source Contributions
### Godot
#### Godot Engine
{{< accordion mode="open" separated=true >}}
  {{< accordionItem title="Add visualization of 3D particle emission shapes" icon="code" >}}
  {{< icon "godot-icn-color-outline" >}} [Release Page](https://godotengine.org/releases/4.4/#emission-shapes-for-3D-particle-systems) \
  {{< icon "github" >}} [Pull Request](https://github.com/godotengine/godot/pull/100113)
  {{< video
      src="portfolio/godot-prs/godot_particle_emission_shape.webm"
      caption="Visualization created by [passivestar](https://bsky.app/profile/passivestar.bsky.social)"
      loop=true
      muted=true
      fit=cover
  >}}
  {{< /accordionItem >}}

  {{< accordionItem title="Implement 2D instance uniforms" icon="code" >}}
  {{< icon "godot-icn-color-outline" >}} [Release Page](https://godotengine.org/releases/4.4/#2D-shader-instance-uniforms) \
  {{< icon "github" >}} [Pull Request](https://github.com/godotengine/godot/pull/99230)
  ![Showcase of the addition of 2D instance uniforms using four Texture2D Nodes with the same material but different instance values for brightness and color](portfolio/godot-prs/godot_2d_instance_uniforms.png "Showcase of the addition of 2D instance uniforms using four Texture2D Nodes with the same material but different instance values for brightness and color")
  {{< /accordionItem >}}

  {{< accordionItem title="Add more useful Visual Shader nodes" icon="code" >}}
  {{< icon "github" >}} [Pull Request](https://github.com/godotengine/godot/pull/72664)
  ![](portfolio/godot-prs/godot_visual_shader_nodes_rotationbyaxis.png "Rotation By Axis")
  ![](portfolio/godot-prs/godot_visual_shader_nodes_screennormalworldspace.png "Screen Normal World Space")
  ![](portfolio/godot-prs/godot_visual_shader_nodes_worldpositiondepth.png "World Position From Depth")
  {{< /accordionItem >}}

  {{< accordionItem title="Add often used built-ins (camera-pos, object-pos, camera-eye etc.) to spatial shaders" icon="code" >}}
  {{< icon "github" >}} [Pull Request](https://github.com/godotengine/godot/pull/63597) \
  Shader language syntax:
  ```glsl
  vec3 node_pos_world = NODE_POSITION_WORLD;
  vec3 camera_pos_world = CAMERA_POSITION_WORLD;
  vec3 camera_dir_world = CAMERA_DIRECTION_WORLD;
  vec3 node_pos_view = NODE_POSITION_VIEW;
  ```

  Visual Shader Nodes:
  ![](portfolio/godot-prs/godot_visual_shader_camera_position.png "Often used built-ins (camera-pos, object-pos, camera-eye etc.) ")
  {{< /accordionItem >}}

  {{< accordionItem title="Implement custom non-trivial Visual Shader nodes" icon="code" >}}
  {{< icon "github" >}} [Pull Request](https://github.com/godotengine/godot/pull/64248)
  Implements the following Visual Shader Nodes:
  - [ProximityFade](https://docs.godotengine.org/en/stable/classes/class_visualshadernodeproximityfade.html#class-visualshadernodeproximityfade) 
  - [DistanceFade](https://docs.godotengine.org/en/stable/classes/class_visualshadernodedistancefade.html#class-visualshadernodedistancefade)
  - [RandomRange](https://docs.godotengine.org/en/stable/classes/class_visualshadernoderandomrange.html#class-visualshadernoderandomrange)
  - [UVPolarCoord](https://docs.godotengine.org/en/stable/classes/class_visualshadernodeuvpolarcoord.html#class-visualshadernodeuvpolarcoord)
  - [Remap](https://docs.godotengine.org/en/stable/classes/class_visualshadernoderemap.html#class-visualshadernoderemap)
  - [LinearSceneDepth](https://docs.godotengine.org/en/stable/classes/class_visualshadernodelinearscenedepth.html#class-visualshadernodelinearscenedepth)

  Godot Docs Credits: Juan Linietsky, Ariel Manzur and the Godot community (CC BY 3.0)
  {{< /accordionItem >}}
{{< /accordion >}}

<!--
### Material Maker
-->

## VFX
**This section is a <abbr title="Work In Progress">WIP</abbr>**


## Tools
A Visual Shader Node Library for the Godot Engine.
{{< github repo="paddy-exe/GodotVisualShader-Extras" showThumbnail=false >}}

A library of helpful functions for Godot 4.0 to use in custom written shaders.
{{< github repo="paddy-exe/ShaderFunction-Extras" showThumbnail=false >}}
