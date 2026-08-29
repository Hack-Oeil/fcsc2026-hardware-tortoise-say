# FCSC 2026 Tortoise Say

Après Shrimp Say, voici Tortoise Say !

Tortoise Say est un système embarqué révolutionnaire utilisant comme base la technologie e-Ink. Une tortue dessinée s’empresse de vous afficher un secret.

Nous vous donnons une capture effectuée à l’analyseur logique de la communication avec l’écran lorsque la tortue était en train d’afficher le flag. L’écran utilisé est un [Waveshare 2.9inch e-paper V2](https://www.waveshare.com/2.9inch-e-paper-module.htm).

Les broches mesurées sur l’analyseur logique sont :

- `D0` : `DIN`
- `D1` : `CLK`
- `D2` : `CS`
- `D3` : `DC`
- `D4` : `RST`
- `D5` : `BUSY`

*Arriverez-vous à retrouver le secret de la tortue ?*

![presentation/assets/images/tortoise-say.jpg](presentation/assets/images/tortoise-say.jpg)


Auteurs : ElyKar / erdnaxe

Origine : [Tortoise Say](https://hackropole.fr/fr/challenges/hardware/fcsc2026-hardware-tortoise-say/)


## Challenge
[files/tortoise-say.vcd.tar.xz](files/tortoise-say.vcd.tar.xz)

-----------

## Installation manuel
Vous n'utilisez pas l'application **les CTFs de Cyrhades** ? C'est dommage !
Mais voici comment installer ce CTF manuellement :

> git clone https://github.com/Hack-Oeil/fcsc2026-hardware-tortoise-say.git

> cd fcsc2026-hardware-tortoise-say

> docker compose -f docker-compose-default.yml up

-----------

## Sur le site officiel hackropole.fr
> https://hackropole.fr/fr/challenges/hardware/fcsc2026-hardware-tortoise-say/
