# Cat & Dog Vision Simulator

What does the same room look like to a cat, a dog, and a person? Explore a two-storey Malaysian terrace house as an orange-and-white tabby, a Shiba Inu, or either of their owners. Look up at the furniture from floor level, compare how the sofa cushions change colour, and switch off the lights to see what each character can still make out.

**[Play the live demo](https://chengwq95.github.io/cat-dog-vision-simulator/)** · English / 中文 · Desktop and touch controls

![Human vision on the left and simulated cat vision on the right, looking at the same living room](docs/compare.jpg)

## Compare human and pet vision

Choose the **cat** or **dog**, turn on **Compare**, and drag the divider across the scene. Start with the sofa cushions, then select **Lights off** to compare the same room after dark.

| Effect | Human view | Cat and dog views |
| --- | --- | --- |
| Colour | Full-colour baseline | Red and green shift towards similar tones. Blue and yellow stay more distinct. |
| Focus | Sharper detail across the scene | Distant objects soften, and objects right by the nose go out of focus. |
| Perspective | Adult eye height | Lower eye height and a wider view change how nearby furniture appears. |
| Low light | Much darker with the lights off | Faint ambient light is amplified, with a stronger effect in cat mode. |

A depth-aware WebGL shader combines colour remapping, distance-based blur, wide-angle distortion, low-light gain and grain, and subtle highlights on moving objects while the player holds still. The effects are approximations designed to make differences in vision visible during play.

| Dog vision in third person | Human and cat vision with the lights off |
| --- | --- |
| ![The Shiba Inu in the kitchen with an owner](docs/dog-kitchen.jpg) | ![Low-light split view of the same room](docs/night.jpg) |

## Explore the house

- **Four playable characters.** Switch between the tabby, the Shiba Inu, and the two owners. Each character stays where you left them during the session.
- **Twelve pet activities and five owner tasks.** Bat the yarn, climb into a cardboard box, or ride the robot vacuum as a pet. Play as an owner to pet the animals, refill their separate bowls, and greet the other owner.
- **Three camera views.** Use first person to see from your character’s eye height, third person to watch them move, or CCTV to switch between four fixed feeds with Malaysia-time timestamps and night infrared.
- **A house with daily routines.** The owners cook, read, and visit the sewing corner. A neighbour walks along the terrace street, and the TV plays a short wildlife sequence during the day. [Watch the TV sequence](docs/river-programme.gif).

## Models and animation

The rebuilt tabby and Shiba Inu are shown below from matching camera angles. The human characters have distinct everyday outfits, and their greeting uses eye contact and gestures that fit what each person is doing. The reader keeps her book in hand, while the cook puts down his utensil before waving. [See the owner models](docs/household-characters.jpg) · [Watch the greeting comparison](docs/household-greeting.webp).

![Before-and-after views of the tabby and Shiba Inu models](docs/pet-models.jpg)

| Interior details | Street and porch |
| --- | --- |
| [Dining set, kitchen sink, and bed](docs/interiors.jpg) · [Dining layout](docs/dining-layout.jpg) · [Furnishings](docs/family-home.jpg) | [Terrace houses, trees, and pavement](docs/street-models.jpg) · [Motorcycle and daily-life details](docs/daily-life.jpg) |
| [Shrine, plants, vacuum, and yarn](docs/house-details.jpg) · [Household tools](docs/household-tools.jpg) | [Mobile character picker](docs/mobile-role-picker.jpg) |

## Controls

| Input | Action |
| --- | --- |
| **W A S D** or **arrow keys** | Move. Hold **Shift** to run. |
| **Click the scene + move mouse** | Look around. Press **Esc** to release the pointer. |
| **Space** | Jump or hop. |
| **E** | Use the nearby interaction. Pets can also meow or bark. |
| **Q** / **R** | Switch within the current pair / open the four-character picker. |
| **1** / **2** / **3** | First person / third person / CCTV. |

On touchscreens, use the left stick to move and swipe the scene to look around. Use the on-screen buttons to jump and interact. Open **Settings** for character, vision, camera, lighting, rain, and graphics options.

Use **EN / 中文** to change the interface language, or share a link with `?lang=en` or `?lang=zh`. Select **Smooth** to disable shadows on slower devices.

## Run locally

The simulator is a static site. It uses Three.js r128 from cdnjs, Web Audio for sound, and bundled character assets.

```bash
git clone https://github.com/chengwq95/cat-dog-vision-simulator.git
cd cat-dog-vision-simulator
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/) in a WebGL-capable browser. For GitHub Pages, select **Deploy from a branch** under **Settings → Pages** and choose `main` and `/ (root)`.

## License and credits

The game code uses the [MIT License](LICENSE). See [asset credits and license notices](assets/CREDITS.md) for character source art and bundled libraries.
