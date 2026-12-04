# Erae Fold

Ton Z Fold pilote l'Erae 2 sans ordinateur. L'appli lit chaque doigt sur la surface, dessine les LEDs,
et envoie ton MIDI dans l'Erae, qui le ressort sur ses prises MIDI A/B vers tes machines.

```
Fold (chargeur inductif) ── USB-C ── Erae 2 (son alim) ── MIDI A ──> SPD-S
                                                     └── MIDI B ──> synthé
```

## 1. Mettre l'appli en ligne (une fois, 5 minutes)

Chrome n'autorise l'accès MIDI qu'aux pages en HTTPS. Le plus simple et gratuit : GitHub Pages.

1. Sur github.com, crée un dépôt public, par exemple `erae-fold`.
2. *Add file > Upload files* : dépose **tous les fichiers de ce dossier** (index.html, manifest.webmanifest, sw.js, les deux icônes).
3. *Settings > Pages* : Source = *Deploy from a branch*, branche `main`, dossier `/ (root)`. Enregistre.
4. Une minute après, l'adresse s'affiche : `https://<ton-pseudo>.github.io/erae-fold/`.
5. Ouvre-la dans **Chrome** sur le Fold, menu ⋮ > **Ajouter à l'écran d'accueil**. L'appli s'ouvre ensuite en plein écran et marche hors ligne.

Pour mettre à jour : remplace `index.html` dans le dépôt, puis relance l'appli deux fois.

## 2. Préparer l'Erae (une fois, avec l'ordinateur)

1. **Erae Lab** : layout avec un élément **API zone** sur toute la surface (42 x 24), Zone Index `0`. Envoie-le dans l'Erae.
2. Sur l'Erae, écran **Routing** : active **USB Device → MIDI A** (et MIDI B).

## 3. À chaque session

1. Fold sur son chargeur, câble USB-C vers le port USB *Device* de l'Erae. L'Erae garde sa propre alimentation.
2. Si Android demande quelle appli ouvrir pour l'Erae, ignore.
3. Lance Erae Fold, touche **Connecter l'Erae**, accepte « contrôle total des appareils MIDI » (indispensable pour les SysEx).
4. Pastille verte « API v2 · zone 42x24 » : tu joues.

## L'appli

- **Miroir** : la surface en grand avec les noms et les valeurs en direct. On peut aussi jouer directement sur l'écran du Fold.
- **Éditer** : glisse un élément pour le déplacer, tire le carré bleu pour le redimensionner. L'onglet Jeu permet de régler chaque élément (note, canal, CC, couleur, vélocité...) et d'en ajouter.
- **Layouts** : plusieurs layouts sauvegardés sur le téléphone, import et export en JSON (compatible avec erae2kit sur l'ordi).
- **MIDI** : choix des ports, limiteur de débit pour le DIN, moniteur des messages.
- **Panic** coupe toutes les notes.

Le clavier a deux modes : **MPE** (canaux 2 à 9, bend ±48, pour un synthé MPE) ou **poly** (un seul canal, aftertouch polyphonique, pour un synthé classique).

## Le point à surveiller : le débit DIN

Une prise MIDI DIN passe environ 3 000 octets par seconde. Les pads et les faders n'en consomment presque rien,
mais quatre doigts qui glissent en MPE peuvent la saturer, et les notes arrivent alors en retard.
Le limiteur (onglet MIDI, actif par défaut à 60 Hz) regroupe les messages continus et laisse toujours passer les notes en priorité.
La pastille « o/s » en haut passe à l'orange à 50 % de la capacité, au rouge à 80 %.

## À vérifier au premier branchement

- **Les SysEx des LEDs ressortent-ils sur MIDI A/B ?** Si l'Erae renvoie aussi les messages d'affichage vers ses prises DIN,
  le débit sera saturé dès que les LEDs bougent (pastille rouge, notes en retard). Dans ce cas : un petit hub USB-C
  avec une interface MIDI USB, et choisis cette interface dans *Sortie MIDI jouée*.
- **Nom des ports** sous Android : l'appli choisit l'Erae toute seule, sinon sélectionne-la dans l'onglet MIDI.
- **Garde l'appli au premier plan** : Android ralentit les pages en arrière-plan. L'écran reste allumé tant qu'elle est affichée.
