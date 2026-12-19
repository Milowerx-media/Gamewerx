# Gamewerx

Browser games by Milowerx Media.

- **Attack of the Xathrax** (`xathrax/`): 3D survival game prototype. Paco, a cutout puppet, travels from Topanga Beach up Topanga Canyon into the Valley. Works with keyboard and mouse or an Xbox controller.

`xathrax/wasteland_town.glb` is the editable world for Blender. The game loads `wasteland_town.json`, the same model in glTF JSON form.

## Putting in a modeled Paco

Export Paco as `paco.glb` and place it in `xathrax/` next to `index.html`. The game loads it automatically and hides the stand-in.

- Units: meters. Any height works; the game scales him to 1.7 m.
- Origin at his feet, facing +Z (glTF forward), Y up.
- Animations (optional), named with these words: `idle`, `walk`, `run`, `attack`, `throw`, `jump`, `climb`.
- Without animations, name the parts `LeftLeg`, `RightLeg`, `LeftArm`, `RightArm`, `Head` and the game swings them itself.
- Name the right hand bone or object `RightHand` so the crowbar, soaker and pistol attach to it.
