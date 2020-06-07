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
