Which graphics driver am I currently using?  This is a constant source of confusion for me, often with conflicting info.

First question is to identify my hardware:
`lspci -v | grep VGA`                                                                                                                                                                            
> 00:02.0 VGA compatible controller: Intel Corporation UHD Graphics 620 (Whiskey Lake) (prog-if 00 [VGA controller])
`lspci -v | grep -i nvidia`                                                                                                                                                                  > 02:00.0 3D controller: NVIDIA Corporation GP107M [GeForce GTX 1050 Ti Max-Q] (rev ff) (prog-if ff)
	Kernel modules: nvidiafb, nouveau

Despite the "VGA controller" appearing on the Intel line, the Nvidia tool seems to indicate I'm using nvidia
`prime-select query`                                                                                                                                                                    > nvidia

`xrandr --listproviders`                                                                                                                                                                    
> 
> Providers: number : 1
> Provider 0: id: 0x45 cap: 0x9, Source Output, Sink Offload crtcs: 3 outputs: 3 associated providers: 0 name:modesetting

`glxinfo | grep OpenGL`                                                                                                                                                                        
> `OpenGL vendor string: Intel`
> `OpenGL renderer string: Mesa Intel(R) UHD Graphics 620 (WHL GT2)`
> `OpenGL core profile version string: 4.6 (Core Profile) Mesa 20.0.4`
> `OpenGL core profile shading language version string: 4.60`
> `OpenGL core profile context flags: (none)`
> `OpenGL core profile profile mask: core profile`
> `OpenGL core profile extensions:`
> `OpenGL version string: 4.6 (Compatibility Profile) Mesa 20.0.4`
> `OpenGL shading language version string: 4.60`
> `OpenGL context flags: (none)`
> `OpenGL profile mask: compatibility profile`
> `OpenGL extensions:`
> `OpenGL ES profile version string: OpenGL ES 3.2 Mesa 20.0.4`
> `OpenGL ES profile shading language version string: OpenGL ES GLSL ES 3.20`
> `OpenGL ES profile extensions:`


Good summary of useful queryies [here](https://www.cyberciti.biz/faq/linux-tell-which-graphics-vga-card-installed/)

The Nvidia driver will not allow you to install a new driver while X is open, so if X is enabled, it must first be exited. The simplest way to exit X is to switch to a TTY console using Ctrl-Alt-F1, login, and run:

sudo init 3
