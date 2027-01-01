# Isaac Sim Soft Body Tutorial (Deformable Jelly, PhysX FEM)

How to make a **soft body in NVIDIA Isaac Sim 6.1**: a jelly that squashes, wobbles and springs back. All scenes from my YouTube tutorial are here, before and after tuning, so you can open them and follow along.

![Default settings against tuned settings](media/default_vs_tuned.jpg)

## Watch the full tutorial on YouTube (13:52)

[![Isaac Sim soft body simulation tutorial on YouTube](media/youtube_thumbnail.jpg)](https://youtu.be/LDJKhErTY3Q)

**▶ [Watch: Isaac Sim Soft Body Simulation Tutorial](https://youtu.be/LDJKhErTY3Q)**. Every step below is shown on screen: I change a value, press Play, and we look at what happens.

More: [Isaac Sim cloth simulation tutorial](https://youtu.be/164QkVScl0c) · [Subscribe to @roboticswithhrithik](https://www.youtube.com/@roboticswithhrithik)

## Download
Click **Code > Download ZIP**, or:

```bash
git clone https://github.com/Hrithik-verma/isaac-sim-soft-body-tutorial.git
```

Keep the `scenes` folder together: every scene loads `scenes/jelly/jelly.usda`.

## Scenes
| File | What it shows |
|---|---|
| `scenes/0_start.usda` | jelly without soft body: start here |
| `scenes/1_before_tuning.usda` | default settings: crushed at landing, floats about 2 cm |
| `scenes/2_after_tuning.usda` | tuned jelly |
| `scenes/3_heavy.usda` | slow version for the FPS part |
| `scenes/4_fast.usda` | fast version for the FPS part |
| `scenes/5_steel_ball.usda` | tuned jelly with a 3 kg steel ball |

Press Stop before you open the next scene. Going straight from one playing soft body scene to another crashed Isaac Sim once in my test.

## Make the soft body
In the video: [3:16 make it a deformable body](https://youtu.be/LDJKhErTY3Q?t=196) · [4:47 hexahedral mesh](https://youtu.be/LDJKhErTY3Q?t=287) · [6:47 why it floats](https://youtu.be/LDJKhErTY3Q?t=407)

1. Open `0_start.usda`. In the Stage, right click `jelly` (the root, not the mesh) > Create > Physics > Deformable > Volume.
2. Tick **Hexahedral Simulation Mesh**, then Create. If the jelly disappears, open `jelly` in the Stage and click `simulation_mesh`.
3. Select `jelly` > Property > **Resolution 10**.
4. Select `collision_mesh`, search `offset`, open **Advanced - PhysX**: **Contact Offset 0.004**, **Rest Offset 0.0005**. Now it doesn't float.
5. Right click `World` > Create > Physics > Physics Material > **Deformable Material**. **Young's Modulus 20000**, **Poisson's Ratio 0.45**.
6. Select `jelly` > "Physics materials on selected models" > choose the new material. Press Play.
7. While it plays, hold Shift and drag the jelly with the left mouse button.

**Debug view:** eye icon in the viewport > Show By Type > Physics > Deformables > All. There you can also switch between simulation mesh, collision mesh, rest shape and bind pose.

## What each setting does
In the video: [6:04 resolution](https://youtu.be/LDJKhErTY3Q?t=364) · [8:10 Young's modulus](https://youtu.be/LDJKhErTY3Q?t=490) · [8:52 Poisson's ratio](https://youtu.be/LDJKhErTY3Q?t=532) · [10:03 solver iterations](https://youtu.be/LDJKhErTY3Q?t=603)

Change one value, press Play, watch, press Stop, try the next one.

| Setting | Too low | Good for this jelly | Too high |
|---|---|---|---|
| Resolution | 3: hardly bends | 10 | 40: 112,752 pieces, slow, too soft again |
| Young's Modulus | 2,000: goes flat | 20,000 | 1,000,000: a brick |
| Poisson's Ratio | 0: sides stay almost as they are | 0.45 | 0.49: 23 % wider when pressed. Never exactly 0.5 |
| Solver iterations | 2: crushed, sinks 5 mm | 16 (default) | 40: same motion, slower |

![Resolution 3, 10 and 40](media/resolution.jpg)

## More FPS
In the video: [11:24 from 17 to 40 FPS](https://youtu.be/LDJKhErTY3Q?t=684)

Start with `3_heavy.usda` (resolution 30, 32 iterations, 240 steps per second). Measured on a low-end GPU, yours will be different.

| Step | Physics per frame | FPS on screen |
|---|---|---|
| Heavy scene | 39.1 ms | 17 |
| 1. Self collision off | 33.8 ms | 18 |
| 2. Resolution 30 to 15 | 27.2 ms | 21 |
| 3. Time steps 240 to 120, iterations 32 to 12 | 7.5 ms | about 40 |

The height of the jelly changes by only 0.7 mm on average.

![Isaac Sim FPS counter after the last step](media/fps.jpg)

- Time steps per second is on the `physicsScene`, under **Scene (PhysX)**. It changes the whole scene. With robots, grasping or fast objects, test again before you lower it.
- Cloth needs self collision. This jelly doesn't.

## Credits and licence
Jelly model by Tomato Owl on Sketchfab, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: skeleton removed, new size and materials. If you use the jelly, keep this credit.
