# Fusion avec mode enfant · Fusion with Kid mode

[Français](#français) · [English](#english)

## Français

Cette variante de [F4HWN Fusion 7.0 (v7.0.0)](https://github.com/armel/uv-k1-k5v3-firmware-custom) pour **Quansheng UV-K1 et UV-K5 V3** propose deux modes au démarrage. **Expert** ouvre Fusion avec ses réglages habituels. **Kid** permet de prêter la radio à un enfant ou à une personne qui débute. Les menus et les raccourcis sont bloqués pour éviter qu’une mauvaise manipulation change les réglages ou quitte le canal par inadvertance.

### Compatibilité

| Modèle | État |
| --- | --- |
| **UV-K1** (PY32F071) | Essais sur cette radio |
| **UV-K5 V3** (PY32F071) | Ciblé par la compilation, essais sur cette radio à faire |
| **Anciens UV-K5** (DP32G030) | Incompatibles avec ce binaire |

### Utiliser la radio

- **Parler** · Maintiens **PTT**, puis relâche pour écouter.
- **Changer de canal en mode Kid** · Maintiens **Side 2** et appuie sur **↑** ou **↓**. Seules les mémoires autorisées défilent. L’écran affiche le nom du canal et sa fréquence de réception. Si le canal n’a pas de nom, son numéro s’affiche.
- **Ouvrir Fusion depuis le mode Kid** · Éteins la radio. Maintiens **Side 1** en la rallumant, puis relâche la touche. Cette session s’ouvre en Expert. L’allumage normal suivant reprend le réglage enregistré.

```mermaid
flowchart LR
    S["Radio éteinte"] -->|"Allumer normalement"| D["Mode enregistré dans BOOT"]
    S -->|"Maintenir Side 1 + allumer"| E["Fusion · Expert pour cette session"]
```

**Repères sur la radio** · Sur l’UV-K1 illustré, Side 1 est la première touche sous le PTT et Side 2 est la suivante. Le bouton marche/volume se trouve au-dessus de la radio. [Voir les photos du fabricant](https://quansheng.store/products/quansheng-uv-k1-8-ham-radio)

### Régler le démarrage et les canaux

Les menus **`BOOT`** et **`KidCh`** sont disponibles dans **Channels** et **All**.

1. Dans **BOOT**, sélectionne **Kid** ou **Expert** avec les flèches. Appuie sur **MENU**, puis confirme à `SURE?`. Ce choix s’applique à chaque allumage normal jusqu’à ce que tu le modifies.
2. Programme les mémoires de la banque Fusion active dans ton logiciel de programmation (CPS). Dans **KidCh**, les flèches parcourent cette même liste. Appuie sur **MENU** pour basculer le canal affiché sur **ON** ou **OFF**. Chaque changement est enregistré immédiatement. **EXIT** ferme le sélecteur.
3. En mode Kid, seules les mémoires programmées et réglées sur **ON** sont accessibles. Si aucune n’est disponible, l’écran affiche `No channels` et le PTT est bloqué.

La sélection est propre à chaque banque Fusion et suit les numéros de mémoire. Si tu remplaces le contenu d’une mémoire autorisée dans le CPS, le nouveau canal devient accessible en mode Kid.

### Compiler et installer

[**Télécharger le binaire pour UV Studio**](f4hwn.fusion-mode-enfant-boot.bin?raw=true) · [Patch source](fusion-kid-mode.patch)

Le patch s’applique depuis la racine d’une copie du [commit F4HWN de référence](https://github.com/armel/uv-k1-k5v3-firmware-custom/commit/83bb4dc1c441c14070b93833dd036eac1937313e).

```sh
git apply fusion-kid-mode.patch
```

Depuis la racine du fork, lance le script Fusion avec Docker installé.

```sh
bash compile-firmware.sh Fusion
```

Le binaire à charger dans UV Studio est `build/Fusion/f4hwn.fusion.bin`. La procédure de connexion et de flash est décrite dans le guide du projet. [Flasher avec UV Studio](https://github.com/armel/uv-k1-k5v3-firmware-custom#flashing-the-firmware-with-uv-studio)

## English

This [F4HWN Fusion 7.0 (v7.0.0)](https://github.com/armel/uv-k1-k5v3-firmware-custom) variant for the **Quansheng UV-K1 and UV-K5 V3** offers two startup modes. **Expert** opens Fusion with its usual settings. **Kid** makes it easier to lend the radio to a child or first-time user. Menus and shortcuts are disabled so accidental key presses cannot change settings or take the radio off the intended channel.

### Compatibility

| Model | Status |
| --- | --- |
| **UV-K1** (PY32F071) | Tested on this model |
| **UV-K5 V3** (PY32F071) | Build target, on-radio testing pending |
| **Older UV-K5 models** (DP32G030) | Incompatible with this binary |

### Use the radio

- **Talk** · Hold **PTT**, then release it to listen.
- **Change channels in Kid mode** · Hold **Side 2** and press **↑** or **↓**. The radio cycles through allowed memories only. The screen shows the channel name and receive frequency. Unnamed channels display their memory number.
- **Open Fusion from Kid mode** · Turn the radio off. Hold **Side 1** while turning it on, then release the button. This session starts in Expert. The next normal power-on uses the saved setting.

```mermaid
flowchart LR
    S["Radio off"] -->|"Power on normally"| D["Mode saved in BOOT"]
    S -->|"Hold Side 1 + power on"| E["Fusion · Expert for this session"]
```

**Find the controls** · On the UV-K1 shown, Side 1 is the first button below PTT and Side 2 is the next one down. The power/volume knob is on top. [See the manufacturer's photos](https://quansheng.store/products/quansheng-uv-k1-8-ham-radio)

### Set the startup mode and channels

Find **`BOOT`** and **`KidCh`** under **Channels** or **All**.

1. In **BOOT**, use the arrows to select **Kid** or **Expert**. Press **MENU**, then confirm at `SURE?`. This choice applies at every normal power-on until you change it.
2. Program the channels in the active Fusion bank using your channel programming software (CPS). In **KidCh**, use the arrows to browse that same list. Press **MENU** to toggle the displayed channel **ON** or **OFF**. Each change is saved immediately. **EXIT** closes the selector.
3. Kid mode offers only programmed memories set to **ON**. If none are available, the screen shows `No channels` and PTT is disabled.

The selection is specific to each Fusion bank and follows memory numbers. If you replace an allowed memory in your CPS, the replacement channel becomes available in Kid mode.

### Build and install

[**Download the firmware for UV Studio**](f4hwn.fusion-mode-enfant-boot.bin?raw=true) · [Source patch](fusion-kid-mode.patch)

Apply the patch from the root of a checkout of the [F4HWN base commit](https://github.com/armel/uv-k1-k5v3-firmware-custom/commit/83bb4dc1c441c14070b93833dd036eac1937313e).

```sh
git apply fusion-kid-mode.patch
```

Run the Fusion build script from the fork root with Docker installed.

```sh
bash compile-firmware.sh Fusion
```

Load `build/Fusion/f4hwn.fusion.bin` into UV Studio. The upstream guide covers connecting the radio and flashing it. [Flash with UV Studio](https://github.com/armel/uv-k1-k5v3-firmware-custom#flashing-the-firmware-with-uv-studio)
