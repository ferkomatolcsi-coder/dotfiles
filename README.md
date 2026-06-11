# Magyarított Terminal Aliasok

Ez a gyűjtemény a klasszikus Linux/macOS parancsokat ülteti át egy sokkal kifejezőbb, magyar nyelvű logikára a dotfiles beállításaim között.

## Telepítés
1. Töltsd le vagy másold a `.magyar_aliases` fájlt a home (`~`) könyvtáradba.
2. Forrásold be (hívd meg) a `.bashrc` vagy `.zshrc` fájlod végéről:

```bash
if [ -f ~/.magyar_aliases ]; then
    . ~/.magyar_aliases
fi
\`\`\`

## Ízelítő a szótárból:
* \`huss\` -> \`rm\` (Törlés)
* \`mas\` -> \`cp\` (Másolás)
* \`csib\` -> \`grep\` (Keresés szövegben)
* \`tedd\` -> \`sudo\` (Rendszergazdai futtatás)
* \`kukk\` -> \`cat\` (Fájl tartalmának kiírása)
