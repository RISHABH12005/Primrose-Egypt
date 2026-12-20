# Primrose Egypt

A Blender character project with five Primrose Egypt model variants, a separate Blade Dancer Mercenary outfit and props file, and source texture maps. Open a `.blend` file from `Model/` in Blender 5.3 or later.

| Blender file | What's inside |
| --- | --- |
| [Primrose-Egypt.blend](Model/Primrose-Egypt.blend) | Primrose Egypt base model. |
| [Primrose-Egypt-1.blend](Model/Primrose-Egypt-1.blend) | Primrose Egypt variant 1. |
| [Primrose-Egypt-2.blend](Model/Primrose-Egypt-2.blend) | Primrose Egypt variant 2. |
| [Primrose-Egypt-3.blend](Model/Primrose-Egypt-3.blend) | Primrose Egypt variant 3. |
| [Primrose-Egypt-4.blend](Model/Primrose-Egypt-4.blend) | Rigged Primrose Egypt variant with glasses, armor, and a staff. |
| [Blade-Dancer-Mercenary.blend](Model/Blade-Dancer-Mercenary.blend) | Separate Blade Dancer outfit and props. |

`Texture/` contains 165 TGA and DDS source maps, including color, normal, roughness, and metallic maps. Keep the source maps if you want to rebuild or customize materials. Git LFS tracks both the Blender files and the texture maps.

## GitHub commands

Install Git LFS and make sure your GitHub account has access to this private repository.

```bash
git lfs install
git clone https://github.com/RISHABH12005/Primrose-Egypt.git
cd Primrose-Egypt
```

To pull updates from `main`, run these commands from the cloned folder:

```bash
git pull --ff-only origin main
git lfs pull
```

To push model or texture changes from your local `main` branch with write access:

```bash
git status
git add -- Model/ Texture/
git diff --cached --stat
git commit -m "Update Primrose Egypt models and textures"
git push origin main
```

## Simplify settings

In **Render Properties → Simplify**, enable **Simplify**. Set **Viewport → Max Subdivision** to **0** for lighter editing or **3** to allow the full subdivision level in the viewport. Set **Render → Max Subdivision** to **0** for a fast draft or **3** for full detail. These settings cap the modifiers; they do not change the subdivision level set on each object.
