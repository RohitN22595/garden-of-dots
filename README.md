# 🌷 Garden of Dots

**15,000 flowers. Millions of dots. Walk through it. Pure code.**

🌐 **Live demo:** https://rohitn22595.github.io/garden-of-dots/

A sunny morning flower garden you can walk through, where every flower is drawn from thousands of coloured dots. Dahlias, roses, tulips, cosmos, daisies, lavender and sunflowers grow in beds around gravel paths, inside a clipped hedge with trees beyond it. No images, no 3D models, no libraries: one `index.html` file with plain WebGL.

![Garden of Dots preview](preview.png)

## ✨ What's in the garden

| Where | What grows there |
| --- | --- |
| **The centre** | A bouquet of big dahlias in seven colours, ringed by lavender |
| **Inner ring** | Beds of dahlias (magenta, sunset, lavender, peach, lemon, fire, coral), some with buds, some half open |
| **Middle ring** | Meadows of tulips (6 colours), cosmos and daisies, with rose bushes lining the paths |
| **Outer ring** | Tall sunflowers turned toward the centre, with lavender, cosmos and roses in front |
| **All around** | Gravel paths, a lawn of grass blades that sway in the wind, a clipped hedge, trees, a morning sun and drifting pollen |

## 🚀 Run it

Open the [live demo](https://rohitn22595.github.io/garden-of-dots/), or download the repo and double-click `index.html`. It works on laptops and phones.

```bash
git clone https://github.com/RohitN22595/garden-of-dots.git
cd garden-of-dots
# then double-click index.html
```

## 🎮 Controls

### 💻 Laptop / desktop

| Input | Effect |
| --- | --- |
| Click | Start walking (captures the mouse; `Esc` frees it) |
| `W` `A` `S` `D` / arrow keys | Walk forward, left, back, right |
| Mouse | Look around, up and down |
| `Shift` | Run |
| `Q` or `C` | Go down (crouch to look at flowers up close) |
| `E` or `Space` | Go up (rise above the garden) |
| Scroll wheel | Zoom in / out |
| `F` / ⛶ button | Fullscreen |

### 📱 Phone / tablet

| Input | Effect |
| --- | --- |
| Left thumb | Joystick: walk |
| Right thumb | Drag to look around |
| ▼ / ▲ buttons | Go down / go up |

| URL option | Effect |
| --- | --- |
| `?still` | Skip the fly-in intro |
| `?q=0.5` | Start at lower quality (faster on old phones) |
| `?view=x,z,yaw,pitch` | Start at a given spot, e.g. `?view=-3.4,-3.9,2.55,-0.3` |

## 🧠 How it works

1. **Every flower is a surface sampled into dots.** A dahlia petal is a curved, cupped, pointed strip; the petals sit on the 137.5° golden-angle spiral, like a real dahlia. Tulip petals wrap around a cup, sunflower seeds fill a golden-angle disc, lavender is whorls of tiny florets.
2. **Petals have a front and a back.** Each dot belongs to one face of its petal, and the GPU hides dots whose face looks away from you, so you see the coloured inside of a flower from above and the paler back from below.
3. **Build once, plant thousands.** Each kind of flower is built once (46 models, about 1.6 million dots) and then planted thousands of times with GPU instancing, each copy with its own position, turn, size and sway.
4. **Level of detail.** The dots of every model are shuffled, so any first part of the list is an even sample of the whole flower. Near flowers draw all their dots; far ones draw only a share, with slightly bigger dots. The page watches its own frame rate and trades detail for speed when needed.
5. **The ground** is a solid layer plus repeated 2 m tiles of dots and grass blades; the GPU decides from each dot's world position whether it is gravel, soil or lawn, and hides grass that lands on a path.

## 🛠 Make it yours

Everything is in the `<script>` of `index.html`.

| Want to change… | Edit |
| --- | --- |
| Flower colours | `DAHLIA`, `ROSE`, `TULIP`, `COSMOS` |
| Where flowers grow / how many | the `grid(...)` calls in `build()` (smaller step = more flowers) |
| Paths | `pathDist()` and `pathD()` in the shaders |
| Sun position | `LIGHT` |
| Sky colours | `SKY_FS` |
| Walking speed | `move()` |
| Dot size | `uDot` in `render()` |

## 👋 About

Made by **Rohit · CodeSmash**: turning code into things you want to watch, share and rebuild yourself.

If you make something with this, tag us on Instagram [@codesmash.rohit](https://www.instagram.com/codesmash.rohit/). We'd love to see it.

- Instagram: [@codesmash.rohit](https://www.instagram.com/codesmash.rohit/)
- Website: [codesmash.in](https://codesmash.in)
- GitHub: [@RohitN22595](https://github.com/RohitN22595)

## 📄 License

[MIT](LICENSE)
