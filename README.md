# accordeur-studio
Accordeur multi instrument
# Accordeur Multi-Instruments, Bourdon & Métronome

Application web autonome (HTML/CSS/JS sans dépendance externe) combinant un accordeur chromatique et ciblé, un bourdon continu, un métronome de précision et des thèmes personnalisables.

## Fonctionnalités

* **Détection de hauteur (Web Audio API)**
  * Modes Chromatique, Auto (corde la plus proche) et Cible verrouillée
  * Jauge analogique haute précision (-50 à +50 cents) avec indicateurs visuels
  * Calibration du diapason La4 de 432 Hz à 446 Hz
  * Affichage des notes en notation internationale (C, D, E…) ou française (Do, Ré, Mi…), avec bascule dièses / bémols
* **Instruments & accordages**
  * **Cordes** : guitare (standards, baissés, open tunings, 7 cordes), basse, ukulélé, mandoline, lap steel / dobro, banjo
  * **Vents (bois & cuivres)** : clarinette Sib, clarinette basse Sib, flûte traversière, hautbois, saxophone alto Mib, saxophone ténor Sib, trompette Sib, cor en Fa, trombone / tuba, avec bascule *Son entendu* / *Note écrite*
* **Bourdon de référence continu**
  * Clavier chromatique, choix d'octave, 3 timbres (*Doux / Pur*, *Riche / Harmonique*, *Accordéon / Org*) et réglage de volume
  * Notes courtes de référence par corde ou repère
* **Métronome (lookahead Web Audio)**
  * Réglage BPM (30–260), Tap Tempo, mesures courantes et irrégulières (dont 6/8 et 7/8), subdivisions, 3 sons et mise en sourdine individuelle des temps
* **Apparence**
  * 6 thèmes enregistrés localement (`Studio Ardoise`, `Ambre Vintage`, `Émeraude Scène`, `Rubis / Bordeaux`, `Cobalt / Bleu nuit`, `Papier Clair`)

## Utilisation et accès au microphone

* **Ordinateur** : fonctionne via un serveur local (`http://localhost:...`) ou en HTTPS.
* **Téléphone / Tablette** : pour activer le microphone (`getUserMedia`), ouvrez l'application en **HTTPS** (par exemple via GitHub Pages). L'ouverture en `file://` ou en `http://` sur une IP locale est bloquée par les navigateurs mobiles ; le bourdon et le métronome restent toutefois utilisables hors ligne.

## Déploiement local rapide

```bash
python3 -m http.server 8080
