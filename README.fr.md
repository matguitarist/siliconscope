# SiliconScope

> [English version](README.md)

Une app Mac native qui montre quelles applications tournent encore sous Rosetta — et trouve les versions Apple Silicon que vous pouvez installer à la place.

**[Télécharger SiliconScope](https://github.com/matguitarist/siliconscope/releases/latest/download/SiliconScope.dmg)** · macOS 14 ou plus récent (mises à jour automatiques via Sparkle).

- **Applications installées :** analyse chaque app dans `/Applications`, `~/Applications` (et tout dossier ajouté) en lisant directement l’en-tête Mach-O pour indiquer Intel, Universelle ou Apple Silicon.
- **Versions Apple Silicon :** pour chaque app Intel uniquement, SiliconScope interroge les casks Homebrew, le flux Sparkle de l’app et l’App Store pour trouver une version native, avec le lien de téléchargement et la commande `brew install --cask`.
- **Processus actifs :** montre les processus actuellement traduits par Rosetta.
- **Journal :** consigne chaque analyse et vérification avec sa source.

Les lanceurs CrossOver pour programmes Windows sont reconnus et étiquetés.

## Compiler

Nécessite Xcode et [XcodeGen](https://github.com/yonaskolb/XcodeGen) :

```sh
xcodegen generate
xcodebuild -project SiliconScope.xcodeproj -scheme SiliconScope build
```
