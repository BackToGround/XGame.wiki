# Render Design

## What We Had Try
We used to do forward rendering in the development of mobile game,the problem is that dynamic lighting is too expensive so we must baked all of the light in the lightmap or lightprobe. Before VR come to be an important thing,Unreal engine4 even do't support forward rendering,I think that's why unreal engine4 looks beautiful but few people will use it to make a mobile game. But XGame is not a mobile game(see XGame Design), so we can use deferred render?Yeah,I had try,but the result is that we can get the wonderful graphic but with obvious anti aliasing,I tried use all kind's of XXAA I can find,all of they work well in the mono render unless in VR,I also think that make the graphic solid is more import to beautiful.So go back to the forward rendering with nothing change?Valve had published a unity plugin called The Lab Render show what they do in the VR Game of Robot Repair,So dynamic lighting even dynamic shadow can use in forward render with some limit if use the valve's render plugin.This is what we choice now.

## XGame Render Pipeline
Single-Pass Forward Rendering and MSAA <br />
Adaptive Quality <br />
GPU Flushing <br />
Single-Pass Stereo rendering <br />
Physically Based Rendering <br />

# Reference
## System
[Android组件设计思想](https://www.kancloud.cn/alex_wsc/androids/472142)

[Android源码阅读](http://androidxref.com/)

[Metal 2 Accelerating graphics and much more](https://developer.apple.com/metal/)

## Hardware
[Switch developer information leaked. Reveals A TON incl. hardware specs](https://www.neogaf.com/threads/rumor-switch-developer-information-leaked-reveals-a-ton-incl-hardware-specs.1343614/)

[Metal 2 on A11 - Overview](https://developer.apple.com/videos/play/tech-talks/602/)

[Android Graphic Architecture](https://source.android.com/devices/graphics/architecture.html#gralloc_HAL)

[Android Graphic](https://source.android.com/devices/graphics)

[Android 显示原理简介](http://djt.qq.com/article/view/987)

[SurfaceFlinger概述](https://www.jianshu.com/p/824a9ddf68b9)

## Software
[Unity Publications](https://unity.com/labs/publications#surface-gradient-based-bump-mapping-framework-2019)

[GPU Instancer:FAQ](https://wiki.gurbu.com/index.php?title=GPU_Instancer:FAQ)

[Community Component – Game breakdowns, visual effects, shaders, and falcons](https://blogs.unity3d.com/2019/04/20/community-component-game-breakdowns-visual-effects-shaders-and-falcons/)

[Playcanvas Lightmapping](https://developer.playcanvas.com/en/user-manual/graphics/lighting/lightmapping/)

[UnityGraphicsProgramming3FrontCover](https://github.com/IndieVisualLab)

[Create High-Quality Light Fixtures in Unity](https://docs.unity3d.com/uploads/ExpertGuides/Create_High-Quality_Light_Fixtures_in_Unity.pdf)

[Fog Effect](https://www.youtube.com/watch?v=ZYnS3kKTcGg)

[Technically Art Harry Alisavakis](https://halisavakis.com/archive/)

[Matcap Shader 详解](https://zhuanlan.zhihu.com/p/37702186?utm_source=wechat_session&utm_medium=social&utm_oi=64364925157376)

[Unity3d Tools](http://kemalakay.com/?page_id=16)

[L.S的博客](http://www.lsngo.net/category/unityshader/)

[Bakery - GPU Lightmapper](https://docs.google.com/document/d/19ZDUAVJA69YHLMMCzc3FOneTM5IfEGeiLd7P_qYfJ9c/edit)

[Sleek Render - Lightning Fast Mobile Post Processing Effects](https://forum.unity.com/threads/sleek-render-lightning-fast-mobile-post-processing-effects.502181/)

[移动平台延迟渲染](https://www.bilibili.com/read/cv779019/)

[GPU-Gems-Book-Source-Code](https://github.com/QianMo/GPU-Gems-Book-Source-Code)

[READINGS ON PHYSICALLY BASED RENDERING](https://interplayoflight.wordpress.com/2013/12/30/readings-on-physically-based-rendering/)

[gdc18 farcry5 地形技术](https://blog.csdn.net/toughbro/article/details/80363643)

[Unity Light Probe Tool](https://github.com/tenghaowang/Unity_GIBlender)

[EXPLORING SCRIPTABLE RENDER PIPELINES IN UNITY 2018.1](http://colourmath.com/2018/tutorials/exploring-scriptable-render-pipelines-in-unity-2018-1/)

[ArchVizPRO Interior Vol](https://forum.unity.com/threads/released-archvizpro-interior-vol-6.533921/)

[Car Paint - Documentation](https://www.beffio.com/car-paint-documentation)

[Metal Best Practices Guide](https://developer.apple.com/library/archive/documentation/3DDrawing/Conceptual/MTLBestPracticesGuide/index.html#//apple_ref/doc/uid/TP40016642-CH27-SW1)

[The science of spherical harmonics at Weta Digital](https://www.fxguide.com/featured/the-science-of-spherical-harmonics-at-weta-digital/)

[Ustwo Google Daydream Experiment](https://github.com/ustwo/daydream-experiment)

[Advances in Real-Time Rendering in 3D Graphics and Games](http://advances.realtimerendering.com/)

[STOCHASTIC ALL THE THINGS: RAYTRACING IN HYBRID REAL-TIME RENDERING](https://www.ea.com/seed/news/seed-dd18-presentation-slides-raytracing)

[HDR+ Pipeline Implementation](http://timothybrooks.com/tech/hdr-plus/)

[Halide: a language for image processing and computational photography](http://halide-lang.org/)

[Scenes for pbrt-v3](https://www.pbrt.org/scenes-v3.html)

[Rendering Resources](https://benedikt-bitterli.me/resources/)

[Rendered In Toolbag](https://marmoset.co/category/artwork/toolbag-art/)

[Physically-Based Rendering in glTF 2.0 using WebGL](https://github.com/KhronosGroup/glTF-WebGL-PBR)

[Xenko Game Engine ](https://github.com/xenko3d/xenko)

[Filament Engine](https://github.com/google/filament)

[playcanvas engine](https://github.com/playcanvas/engine)

[The Lighting technology of detroit become human](https://onedrive.live.com/view.aspx?resid=2D3772AA1DA2974D!704&ithint=file%2cpptx&app=PowerPoint&authkey=!AJ-EXaULlG4k6-0)

[Krzysztof Narkowicz Engine / Graphics Programmer](https://knarkowicz.wordpress.com/)

[8-Bit Graphic Time of Day Demo](http://www.effectgames.com/demos/worlds/)

[The Lab Renderer Available Now for Unity 5.4](https://steamcommunity.com/games/250820/announcements/detail/604985915045842668)

[Creator of Doom John Carmack shows his reality at E3 2012](https://www.youtube.com/watch?v=GVDXXfbz3QE)

[VR Distortion Correction Using Vertex Displacement for Cardboard Apps - Google I/O 2016](https://www.youtube.com/watch?v=yJVkdsZc9YA&index=57&list=FLXjcnMS6vU193V4hb1gzksA)

[Siggraph 2017 - Mastering Unity VR Rendering](https://www.youtube.com/watch?v=axbAxX2qSzs&index=9&list=LLXjcnMS6vU193V4hb1gzksA)

[Google I/O 2017 - All Sessions](https://www.youtube.com/playlist?list=PLOU2XLYxmsIKC8eODk_RNCWv3fBcLvMMy)

[Enhancing VR Immersion with the CPU in Star Trek™: Bridge Crew](https://software.intel.com/en-us/articles/enhancing-vr-immersion-with-the-cpu-in-star-trek-bridge-crew)

[GPU Zen](https://gpuzen.blogspot.hk/)

[SIGGRAPH 2017 Real Time Live](https://www.youtube.com/watch?v=hpuEdXn_M0Q)

[Virtual Reality Best Practices](https://docs.unrealengine.com/latest/INT/Platforms/VR/ContentSetup/)

[Oculus Best Practices](https://developer.oculus.com/design/latest/concepts/book-bp/)

[John Carmack: Steps to Avoid Aliasing in VR](https://www.facebook.com/permalink.php?story_fbid=1818885715012604&id=100006735798590)

[Temporal Reprojection Anti-Aliasing](https://github.com/playdeadgames/temporal/)

[Technical Artist Learning Bookmark：PBR](https://tachen.github.io/tachen.github.io/2017/09/04/Technology-Artist-Learning-Bookmark-PBR/)

[Getting Started in VR | Live Training | Unreal Engine](https://www.youtube.com/watch?v=afodIcU_vK4)

[Best VR Game | Unreal E3 Awards by GamesBeat](https://www.youtube.com/watch?v=_jyNSBZaSNM&list=PLZlv_N0_O1gYufd6k3Qq3Wj2QBC1kdP7R&index=18)

[Qualcomm & Unity技术开放日](http://www.itdks.com/eventlist/detail/1390)

[Oculus Connect: Integrating the Oculus Rift into Unreal Engine 4](https://www.youtube.com/watch?time_continue=6&v=0oM6Xe7fT-8)

[Uncharted 4's Technical Art Culture](https://www.youtube.com/watch?v=aZJQuHZQakQ&list=PLF8ktr3i-U4C2WCZriGOFMS0cHDag2gKu&index=2)

[Fast and Flexible: Technical Art and Rendering For The Unknown](https://www.youtube.com/watch?v=Xv5EtQHZCnI&list=PL2e4mYbwSTbb62aBzyKM6U7mfnEcJceyy&index=5)

[SIGGRAPH2016](http://advances.realtimerendering.com/s2016/)

[Adrian Couueges](http://www.adriancourreges.com/)

[ReShade](https://reshade.me/)

[《镇魔曲》影视后期合成大师课](https://www.bilibili.com/video/av10383286)