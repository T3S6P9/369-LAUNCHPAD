# 🎚️ Jouer sans lag : les réglages des appareils

LP369X tourne dans Chrome sur une tablette Android, avec un petit serveur dans Termux, ou dans l'appli Android LP369X. Il peut envoyer le son par le Wi-Fi à un téléphone ou à un PC. Ces réglages viennent d'une recherche sur les coupures, le lag et la dérive des séquences (décembre 2026). Ils ne demandent rien d'autre que les menus des appareils.

## Sur la tablette

1. **Branchée au chargeur** pendant le jeu, sans coque, à l'abri du soleil. Branchée, Android ne passe pas en veille profonde (Doze), et le processeur chauffe moins vite.
2. **Termux (ou l'appli LP369X) sans limite de batterie** : Paramètres › Applications › Termux (ou LP369X) › Batterie › **Sans restriction**.
3. **Samsung** : Paramètres › Batterie › Limites d'utilisation en arrière-plan : Termux dans les **Applis jamais en veille**, et **Mettre les applis inutilisées en veille** désactivé.
4. **Android 14 ou plus** : Options pour les développeurs › **Désactiver les restrictions des processus enfants**. Sinon, Android peut arrêter le serveur (« signal 9 »).
5. Dans Termux, lancer le serveur avec **`termux-wake-lock`** devant : le processeur reste éveillé (ça marche seulement avec le n°2).
6. **Écran allumé**, la page au premier plan, pas d'économiseur d'énergie.

## Sur le téléphone ou le PC qui reçoit le son

7. **Écran allumé**, la page au premier plan.
8. Sur un PC : couper l'économie d'énergie de la carte Wi-Fi, ou mieux, un **câble Ethernet**.
9. **Casque filaire ou USB** pour jouer, jamais Bluetooth : le Bluetooth ajoute un retard qui peut dépasser 150 ms.

## Sur la box Wi-Fi

10. Mettre les appareils sur le **5 GHz**, près de la box.
11. Si la box le permet : **DTIM = 1**, et couper les modes « éco » ou « green » du Wi-Fi. La radio Wi-Fi des appareils s'endort moins, et le son arrive moins par rafales.

## Mesurer avant et après

Depuis la v36.78, un **appui long sur BPM** ouvre le BPM LOG. Sa première ligne compte, depuis le lancement, les **coupures du son** (Chrome 146 ou plus), les **doubles croches perdues** par l'ACID et les **départs de pads en retard**. Joue 5 minutes, note les chiffres, change un réglage, recommence.

---

## English (short)

- **Tablet**: keep it on the charger; Termux battery set to *Unrestricted*; on Samsung, add Termux to *Never sleeping apps*; on Android 14+, turn on *Disable child process restrictions* in Developer options; start the server with `termux-wake-lock`; keep the screen on.
- **Receiving phone or PC**: screen on, page in front; on a PC, turn off Wi-Fi power saving or use Ethernet; play with wired or USB headphones, never Bluetooth.
- **Router**: 5 GHz, close to the box; DTIM 1 and no "eco" Wi-Fi modes if available.
- **Measure**: since v36.78, a long press on BPM opens the BPM LOG; its first line counts sound dropouts (Chrome 146+), lost ACID 16th notes and late pad starts since launch.

---

<div align="center">

**Code source privé : tous droits réservés.** · *Source code is private. All rights reserved.*

**@the_stoned_psylosopher** · © 2026 The Stoned Psylosopher · The Strange 369 Project

</div>
