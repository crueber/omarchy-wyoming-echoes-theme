# Wyoming Echoes for Omarchy

**Wyoming Echoes** — Nine native 4K (3840×2160) WPA-gouache & psychedelic screenprint landscapes of Wyoming — five dramatic lighting-and-motion intros, three seamless natural-motion loops, and one static 4K vista.

▶ **[Watch all 8 animations & 9 vistas live side by side](https://crueber.github.io/omarchy-wyoming-echoes-theme/)** (click any scene for a native 4K lightbox — or open [`index.html`](index.html) locally)

![Wyoming Echoes desktop preview](preview.png)

![All 9 scenes of Wyoming Echoes for Omarchy](screenshots/wyoming-echoes.webp)

## Scenes

| Wallpaper | Location | Animation |
| --- | --- | --- |
| [1. Devils Tower (Mato Tipila)](backgrounds/1-devils-tower-twilight.webp) | Crook County | [Intro (6s)](backgrounds/intros/1-devils-tower-twilight.mp4) — Pre-sunset blue hour sweeps into coral-magenta alpenglow across Devils Tower while flow-advected lenticular clouds swirl around the crown and Belle Fourche River reflections ripple with golden glints. |
| [2. Bighorn Mountains — Cloud Peak Tarn](backgrounds/2-bighorn-cloud-peak-tarn.webp) | The Bighorns | [Seamless loop (8s)](backgrounds/loops/2-bighorn-cloud-peak-tarn.mp4) — Bold Gerstner swells and sunlit specular glints animate Cloud Peak’s reflection while flow-advected cloud veils and volumetric alpine mist drift across the peaks beneath living twilight light. |
| [3. Vedauwoo Granite Monoliths](backgrounds/3-vedauwoo-granite-monoliths.webp) | Laramie Range | [Intro (6s)](backgrounds/intros/3-vedauwoo-granite-monoliths.mp4) — Cool blue-hour granite ignites into fiery coral-tangerine rim light and glowing golden aspens while flow-advected dusk clouds roll overhead and volumetric valley mist weaves around the boulders. |
| [4. Flaming Gorge — Red Canyon Overlook](backgrounds/4-flaming-gorge-red-canyon.webp) | Sweetwater County | [Intro (6s)](backgrounds/intros/4-flaming-gorge-red-canyon.mp4) — Shadowed dusk canyon walls blaze from rim to waterline in fiery vermilion sunlight while directional reservoir currents, Gerstner swells, and sunset cloud bands glide smoothly across the gorge. |
| [5. Grand Teton — Schwabacher Landing](backgrounds/5-tetons-schwabacher-mirror.webp) | Teton Range | [Intro (6s)](backgrounds/intros/5-tetons-schwabacher-mirror.mp4) — Pre-dawn slate peaks ignite into coral-and-saffron alpenglow simultaneously across mountains and mirror pond while volumetric dawn fog glides above the water and expanding ripples shimmer. |
| [6. Wind River — Cirque of the Towers](backgrounds/6-cirque-of-the-towers.webp) | Wind River Range | [Seamless loop (8s)](backgrounds/loops/6-cirque-of-the-towers.mp4) — Flow-advected storm clouds roll overhead, volumetric mountain mist veils sweep past Pingora and War Bonnet spires, shifting sunlight breathes across the cirque, and Lonesome Lake ripples boldly. |
| [7. Shell Falls (Bighorn Mountains)](backgrounds/7-bighorn-shell-falls.webp) | The Bighorns | Static 4K wallpaper — High-resolution 4K WPA-gouache vista of Shell Falls plunging over red-granite canyon ledges into a turquoise plunge pool and backlit rose-gold spray. |
| [8. Red Desert — Killpecker Dunes & Boar’s Tusk](backgrounds/8-red-desert-boars-tusk.webp) | Red Desert | [Intro (6s)](backgrounds/intros/8-red-desert-boars-tusk.mp4) — Overcast desert storm breaks into molten marigold horizon fire lighting the sculpted coral dunes while flow-advected sand plumes and wind-driven streaks whip off both crests beneath rolling clouds. |
| [9. Snowy Range — Medicine Bow & Mirror Lake](backgrounds/9-snowy-range-mirror-lake.webp) | Medicine Bow | [Seamless loop (8s)](backgrounds/loops/9-snowy-range-mirror-lake.mp4) — Bold multi-harmonic Gerstner swells and bright specular glints ripple the turquoise-coral-orchid quartzite reflection while flow-advected sunset sky bands glide smoothly beneath living alpenglow. |

Each animation also has a lightweight `640×360` web preview in [`screenshots/web/`](screenshots/web/).

## Use the theme

Install directly with Omarchy:

```sh
omarchy theme install https://github.com/crueber/omarchy-wyoming-echoes-theme
omarchy theme set "Wyoming Echoes"
```

Or from a local clone:

```sh
git clone https://github.com/crueber/omarchy-wyoming-echoes-theme
cd omarchy-wyoming-echoes-theme
ln -sT "$PWD" ~/.config/omarchy/themes/wyoming-echoes
omarchy theme set "Wyoming Echoes"
```

Cycle between the 9 animated scenes anytime with `Super + Ctrl + Space` or `omarchy theme bg next`. If intros are disabled on your system, enable them with `omarchy theme bg intro enable`.

## Palette

The [color palette](colors.toml) pairs a midnight canyon-slate background (`#080a12`, luminance `0.0031`) with warm parchment foreground (`#f2eadc`, **16.54:1 AAA** contrast) and deep twilight slate selection (`#232a42`, **11.87:1 AAA**). Accents draw from Flaming Gorge vermilion-gold (`#ff9e4a`, 9.64:1), electric turquoise (`#4cd8ce`, 11.31:1), Bighorn alpenglow coral (`#ff7582`, 7.64:1), aspen gold (`#ffd46b`, 14.01:1), sage-pine emerald (`#72d49b`, 10.92:1), high-plains azure (`#79b8ff`, 9.52:1), twilight violet (`#c98ff2`, 8.18:1), and sandstone clay (`#c78e67`, 7.05:1). The 45° vermilion-gold-to-turquoise active Hyprland border (`rgba(ff9e4aff) rgba(4cd8ceff) 45deg`) ties the desktop to the canyons and alpine waters.

## Note & License

Original AI-assisted WPA-gouache / psychedelic-screenprint artwork was generated with Nano Banana and animated locally at native 4K (`3840×2160`) using a custom compiled C99 + OpenMP procedural VFX engine (dual-phase vector flow-map advection, Gerstner water reflections, ballistic waterfall/geyser particles, volumetric steam/fog puffs, pixel-locked lighting reveals, and articulated wildlife rigging). Theme configuration, documentation, artwork, and showcase code are released under the [MIT License](LICENSE).
