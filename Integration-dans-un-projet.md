Ce guide ajoute l’écran de personnalisation d’Avatar Studio à un projet **Godot 4.7.2**. L’exemple commence avec Ari, puis montre comment utiliser un modèle différent.

## 1. Copier le module et la démo

Copie `addons/avatar_studio/` de l’archive dans le dossier `addons/` de ton projet. Si le dossier n’existe pas, crée-le. Pour vérifier l’intégration avec Ari, copie aussi `demo/modeles/` en gardant ce chemin dans ton projet.

## 2. Ajouter l’écran d’édition

Crée une scène **Interface utilisateur** avec un nœud racine **Control**. Applique la disposition **Rectangle complet** à ce nœud, attache le script suivant, puis lance la scène avec **F6**.

```gdscript
extends Control

const CATALOGUE := "res://demo/modeles/catalogue.json"
const SAVE_PATH := "user://avatar_look.cfg"

func _ready() -> void:
	var editor := AvatarStudioEditor.new()
	editor.catalogue_path = CATALOGUE
	editor.catalogue_loaded.connect(_load_look.bind(editor))
	editor.save_requested.connect(_save_look)
	add_child(editor)
	editor.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)

func _save_look(choices: Dictionary) -> void:
	var config := ConfigFile.new()
	config.set_value("avatar", "choices", choices)
	if config.save(SAVE_PATH) != OK:
		push_warning("Impossible d’enregistrer l’apparence.")

func _load_look(editor: AvatarStudioEditor) -> void:
	var config := ConfigFile.new()
	if config.load(SAVE_PATH) != OK:
		return
	var choices: Variant = config.get_value("avatar", "choices", {})
	if choices is Dictionary and not editor.restore(choices):
		push_warning("L’apparence enregistrée ne correspond plus au catalogue.")
```

Sélectionne une coiffure, clique sur **Enregistrer**, puis relance la scène. L’éditeur transmet les identifiants des options avec `save_requested`. Ce script les garde dans un fichier local. Dans un jeu avec plusieurs profils, remplace ce fichier par la sauvegarde du joueur concerné.

Pour afficher le bouton **Fermer**, définis `editor.show_close_button = true` et connecte `editor.close_requested` à ta navigation avant `add_child(editor)`.

## 3. Utiliser ton propre avatar

1. Place ton modèle GLB ou ta scène Godot dans `res://avatars/`. Prépare les pièces interchangeables comme des nœuds 3D distincts avec des noms uniques. Dans l’exemple, les deux coiffures sont nommées `HairShort` et `HairLong`.
2. Crée le fichier `res://avatars/catalogue.json` à côté du modèle. Dans cet exemple, `model` est un chemin relatif au catalogue.

```json
{
  "name": "Mon avatar",
  "model": "avatar.glb",
  "default": { "hair": "short" },
  "categories": [
    {
      "id": "hair",
      "label": "Cheveux",
      "framing": "face",
      "items": [
        { "id": "short", "label": "Courts", "group": "HairShort" },
        { "id": "long", "label": "Longs", "group": "HairLong" }
      ]
    }
  ]
}
```

3. Dans le script, remplace la valeur de `CATALOGUE` par `"res://avatars/catalogue.json"`. Donne aussi un nouveau fichier de sauvegarde à ce catalogue, par exemple `"user://mon_avatar.cfg"`. Lance la scène et vérifie que chaque option affiche la bonne pièce.

Conserve les identifiants `id` si des joueurs ont déjà enregistré leur apparence. Pour ajouter des vêtements, couleurs ou expressions, appuie-toi sur les clés `section`, `material` ou `morph` du [catalogue d’Ari](https://github.com/wirdman03/avatar-studio-godot/blob/v0.1.0-preview.1/demo/modeles/catalogue.json) et la [référence du format](https://github.com/wirdman03/avatar-studio-godot/blob/v0.1.0-preview.1/README.md#catalogue).

## Afficher le même avatar ailleurs dans le jeu

Ajoute un `AvatarStudioCharacter` à ta scène 3D. Appelle `configure(catalogue_path)`, qui renvoie `OK` si le modèle est chargé, puis `restore(choices)` avec les choix du joueur. Ce composant affiche le modèle sans ouvrir l’éditeur. Les variantes doivent correspondre au même catalogue.

## Exporter le projet

Dans **Projet → Exporter → Ressources**, ajoute le chemin du catalogue JSON aux filtres d’inclusion des fichiers non reconnus comme ressources, par exemple `avatars/catalogue.json`. Si tu exportes une sélection de ressources, assure-toi d’inclure aussi le GLB ou la scène référencée par le catalogue. Lance un export de test et ouvre l’éditeur dans la version exportée. [Documentation Godot sur l’export](https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html)

[Retour au wiki](https://github.com/wirdman03/avatar-studio-godot/wiki) · [Installer ou essayer la démo](https://github.com/wirdman03/avatar-studio-godot/wiki/Installation)
