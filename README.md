# Las Islas Marías

**Nadie viene. Hay que salir.**

Las Islas Marías es un juego cooperativo de cartas. El ferry de San Blas no vuelve y el grupo queda en el archipiélago, frente a Nayarit. De día recolectan y fabrican la salida. De noche aguantan. Juegan de 3 a 10. Esta carpeta deja ver la edición de navegador. La edición de mesa, en cartas tamaño poker, sigue en el proyecto privado y todavía no tiene un PDF para imprimir. El código completo es privado. El juego es obra del autor, con todos los derechos reservados.

[Play the demo](https://quarisii.github.io/islas-marias-showcase/)

## The game

You are on the Islas Marías, the old penal colony off the coast of Nayarit. The ferry from San Blas does not come back. The Pacific is the fence. The group has to build a way off: a panga, the plane on the airstrip, or the Magdalena lighthouse, which means a generator and gasoline, still lit at dawn. Everyone at 0 energy is the loss. There is no night limit. They keep going until they leave or no one is left.

A round goes like this:

1. Night. Read what happened. The first night is always "El ferry no llegó".
2. Morning check. At 1 energy you draw a Locura card and act it out for the table.
3. Day. Each living player picks one job: forage, stay, or keep watch.
4. La velada. Eat, share, and craft by the fire. The way off is built here.
5. Night again.

Three to ten people play at one table. The rules sheet in the private project puts a game at about 25 to 45 minutes, ages 10 and up. On one device you can also play alone, with up to four companions and a separate group of presos, or run a hotseat practice and move every chair yourself.

The browser edition is the demo in this folder. The screen is in Spanish. There is no account. The private project also wraps that same page in an Android debug shell (Capacitor). That shell is a debug build on a phone, and it is absent from this folder. The print edition is the table game the rules were written for, poker-size cards. What exists today for print is a card catalog: every card, in Spanish, as a document. A poker-sheet PDF is still to come. A screenshot of the catalog is below.

## Screenshots

![Setup screen, with solo play and hotseat practice](screenshots/setup.png)

Setup. Solo play, or a hotseat practice on this device.

![The table mid-game, with seats and the day job](screenshots/board.png)

Mid-game, on Isla María Madre.

![A card close-up](screenshots/card.png)

A card up close.

![The card catalog, a printable list of every card](screenshots/catalog.png)

The card catalog. It is the print reference in the project: a document of every card. It is the list you would print and read, ahead of a sheet of poker cards.

## Play

[Play the demo](https://quarisii.github.io/islas-marias-showcase/). The button on that page opens the game at `demo/index.html`.

To try the folder on your own machine, serve this directory with any static file server and open the index. That is the same layout GitHub Pages uses when this folder is the site root. Paths are relative. There is no build step and no server process in the game itself.

In the demo you can choose **Jugar solo** or **Practicar en este aparato**. A room code for several phones belongs to the private Node server, and that server is not in this copy.

## Built with Grok

Fred Daniel builds this game on his own, with Grok and with Grok Build agents. In the private repository, the roadmap from 15 September 2026 and the later build briefs split the work the same way: he keeps the direction and the table playtests, and a coding agent takes a scoped chunk. The git history from 15 September 2026 through 20 October 2026 is 85 commits under the names Fred and Quarisii. This page does not mark which lines an agent wrote.

## Rights

The full source stays private. Las Islas Marías is Fred Daniel's original work. All rights reserved. The terms are in `NOTICE`. This folder is a public look at the game. Copying the rules, the text, or the art needs the author's permission.

## What is in this folder

- `index.html`, the landing page
- `demo/`, the browser game (minified scripts, the card art, no server)
- `screenshots/`
- `NOTICE`
- `profile-README.md`, a draft for the GitHub profile at Quarisii/Quarisii
- `.nojekyll`, so GitHub Pages serves the files as they are
