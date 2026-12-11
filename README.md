# 📺 Antenne Rouge — CTF « studio TV en direct »

> 21h42. Finale du **Grand Vote** sur TéléNova, en direct. Les votes pour le candidat n°3 explosent et personne ne comprend pourquoi.
> Tu débarques en régie comme « stagiaire »... mais tu es là pour démasquer le tricheur avant 22h00.

CTF jouable entièrement dans le navigateur : un **terminal simulé** de la machine de régie, un **réseau interne** à interroger avec `curl`, et un **conducteur** de 20 drapeaux à valider.

## Lancer le jeu

Ouvre `index.html` dans un navigateur, ou active GitHub Pages sur la branche `main`. Aucune installation, aucun serveur. liens web https://vbenji23.github.io/antenne-rouge-ctf/

## Les 20 épreuves

| Catégorie | Épreuves |
|---|---|
| Reconnaissance | Générique de début · Coulisses interdites · Chaîne cachée |
| Web | Rôle de composition · Laissez-passer en blanc · Le bulletin d'un autre · Recherche d'auditeur · Vote pondéré |
| Stéganographie | Lecture du prompteur · Encre invisible |
| Crypto | Sous-titrage · Mosaïque · Purge programmée |
| Forensic | Pièce jointe · Qui vote si vite ? · Signature du robot · Mémoire de Git |
| Enquête | Badge suspect |
| Système | Lecture seule ? |
| Final | Fin d'antenne |

**2 500 points** au total. Chaque épreuve a un indice optionnel.

## Notions travaillées

Commentaires HTML, `robots.txt`, manipulation de cookies, JWT `alg: none`, IDOR, injection SQL, signature avec secret exposé, stéganographie (acrostiche, caractères de largeur nulle), ROT13, hexadécimal, XOR, base32/base64, analyse de logs (`cut | sort | uniq -c`), historique Git, virtual hosts, élévation de privilèges via `sudo less` (GTFOBins).

## Terminal

`ls`, `cd`, `cat`, `grep`, `head`, `tail`, `wc`, `sort`, `uniq`, `cut`, `xxd`, `base64`, `sha256`, `curl`, `git`, `sudo`... avec pipes `|`, historique et complétion Tab. Tape `help` en jeu.

## Règles

- Format des drapeaux : `ANTENNE{...}`
- Les drapeaux sont vérifiés par empreinte SHA-256 ; les données du jeu sont obfusquées. Lire le code source pour récupérer les réponses, c'est passer à côté du jeu.
- La progression est enregistrée dans le navigateur.

---

⚠️ TéléNova, ses employés et l'émission sont **entièrement fictifs**. Projet pédagogique réalisé dans le cadre de ma formation en cybersécurité à Guardia Cyber School. Aucune solution ni write-up n'est publié.
