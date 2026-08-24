# dronius-haze-V2-eurorack
![dronius haze v2 eurorack](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/dronius_haze.jpg)
The dronius is a series of rotating magnetic field synthesizers developed by ear modular. The version released here, Haze, is the Eurorack format. It uses a motor to drive a rotating turntable, with magnets placed on the turntable. Hall sensors detect changes in the magnetic field and generate signals, which are then used to produce sound waves.
Haze has only one turntable, but underneath it there are three Hall sensors, generating three channels of sound waves with phase differences of 120° respectively. These three channels are each sent through their own volume control and then mixed together to produce the final complex waveform output.
Haze features a speed control that theoretically supports linear control, i.e. responding to V/OCT. However, due to the physical damping and jitter of the motor's rotation, as well as the transitions during speed changes, it cannot respond to control signals as promptly as other VCOs. This is also part of Haze's unique charm.
PCB features of Haze: Most components are concentrated on the front side, with only the LM317 and a 2×5P pin header needing to be soldered on the back. The use of single-sided SMT assembly is recommended.
The front panel and turntable of Haze can be made using PCBs. Two turntable options are provided: a 12-magnet version and a 16-magnet version. The 16-magnet version produces a higher pitch than the 12-magnet version. Choose one version; it cannot be swapped later.
In addition to the PCB, building Haze requires the following parts: an R300C motor, a 2mm shaft bushing, a 3D-printed motor mount, a transparent acrylic turntable cover, six 2mm screws, and a number of 3×0.5mm strong magnets. The 3D-printed motor mount and the transparent acrylic turntable cover have models already provided. It is recommended that the motor mount be printed with materials like PETG.
You will also need adhesives for bonding the magnets, PCBs, and acrylic. In particular, a dedicated glue must be used for acrylic bonding to avoid whitening of the acrylic.
When paired with a reverb effect unit, the dronius Haze is especially well suited for creating drone-style music.

drnius是ear modular开发的一系列旋转磁场合成器，这里发布的haze是eurorack版本。由一个电机带动转盘旋转，转盘上有磁铁，霍尔传感器感应磁场变化发送信号，由此得到音波。
haze只有一个转盘，但转盘下有三个霍尔传感器，可形成三路音波，分别相差120°相位。三路音波经各自的音量调节后混合得到最终的复杂音波输出。
haze有一个速度控制，理论上支持线性控制，即响应V/OCT.但因为电机转动的物理阻尼和抖动，以及速度变化时的过度，并不能如其他VCO一般及时响应控制。这也是haze独有的魅力。
haze的电路板特点：大部分元件均集中在正面，背面仅有LM317和2X5P排针需要焊接。推荐使用单面SMT工艺。
haze的面板和转盘可使用PCB制作，转盘提供两款12磁铁位和16磁铁位两款，16磁铁位音高比12磁铁位音高更高，选择一款即可，后续不可随意更换。
除电路板外，制作haze还需准备R300C电机、2MM轴套、3D打印电机架、透明亚克力转盘盖、2MM螺丝X6、3X0.5MM强磁铁若干，其中3D打印电机架和透明亚克力转盘盖已提供模型，电机架推荐使用PETG类的材质进行打印。
制作haze还需要可以粘接磁铁、PCB和亚克力的胶水，特别是亚克力粘接胶水一定要使用专用胶水，避免亚克力发白。
配合混响效果器，dronius haze非常适合于制作drone风格的音乐。

制作过程 Build process:

Attach the acrylic cover to the square cutout on the back side of the front panel. Pay attention to the orientation of the acrylic cover — the top and bottom edges are wider, while the left and right edges are narrower.
将亚克力盖从面板背面粘接到方形开窗处，注意亚克力盖方向，边缘上下宽，左右窄；
![make panel](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/01-make%20panel.jpg)
Place the magnets onto the designated positions on the back of the turntable in the order N-S-N-S..., with the pole facing upward.
将磁铁按N-S-N-S....朝上的顺序粘贴到转盘背面指定位置；
![make plate](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/02-make%20plate.jpg)
Solder all components. For jacks and potentiometers, first use the front panel to determine their positions before soldering.
焊接完成所有元件，注意插口和电位器请先使用面板确定位置再焊接；
![make pcb](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/03-make%20pcb.jpg)
Secure the motor inside the motor mount using 2mm screws. Install the 2mm shaft bushing onto the motor shaft, leaving enough space for mounting the turntable.
将电机固定于电机支架中，使用2MM螺丝固定电机支架，2MM轴套装在电机轴上，留出安装转盘的空间；
![motor mount](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/04-motor%20mount.jpg)
Adjust the length of the motor leads.
调整电机导线长度；
![motor wire](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/05-motor%20wire.jpg)
Secure the motor mount to the back of the PCB using 2MM screws, and solder the wires. Note that the black wire is ground.
使用2MM螺丝将电机支架固定到PCB背面,并焊接导线，注意黑线为地。
![motor solder](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/06-motor%20solder.jpg)
Attach the turntable to the motor shaft. A drop of glue may be applied at the shaft bushing for better fixation. Ensure that the turntable can rotate freely under the motor's drive without rubbing against other components. Keep a safe distance of 1–2 mm between the magnets and the components on the PCB.
将转盘固定到电机轴，可在轴套处滴上胶水以实现更好的固定，注意要保证转盘能在电机带动下自由旋转，不和其他元件有摩擦，磁铁和PCB上的元件距离1-2MM为安全距离；
![plate install](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/07-plate%20install.jpg)
Mount the front panel, jack nuts, potentiometer nuts, and potentiometer knob caps.
安装面板、插口螺母、电位器螺母、电位器旋钮帽；
![complete](https://github.com/Dogone23/dronius-haze-V2-eurorack/blob/main/08-complete.jpg)
