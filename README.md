# Dual PDF reader

A desktop app to read two PDF documents side by side, and turn their pages together or separately.

> Archived student project, made by a team of four in the second year of a computer science degree at IUT de Rodez (2021-2022). The subject was proposed by J. Mathieu.

![Two windows showing page 3 of the same guide, in English and in French](docs/preview.png)

## Features

- Up to two windows, each with its own document, or twice the same one
- Independent mode, or synchronized mode where both documents change page together
- Zoom to 50%, 100% or 150%, or fit to the page or its width
- Full screen
- Keyboard shortcuts for every action, which can be changed and are saved

The interface is in French.

## Getting started

Requires Java 14 or later. The PDF library, [Apache PDFBox](https://pdfbox.apache.org), is included in `lib`.

```sh
git clone https://github.com/LucasVbr/dual-pdf-reader.git
cd dual-pdf-reader
javac -encoding UTF-8 -cp "lib/*" -d out $(find src -name '*.java')
java -cp "out:lib/*" lecteur_pdf.GestionFenetre
```

On Windows, run these commands in Git Bash and replace `out:lib/*` with `out;lib/*`.

To try the synchronized mode, open [`guide-en.pdf`](examples/guide-en.pdf) and [`guide-fr.pdf`](examples/guide-fr.pdf), one in each window. `corrupted.pdf` shows how the app handles an invalid file.

On the first launch, the app reports that `raccourcis.save` is missing, then creates it with the default shortcuts.

## Main shortcuts

| Action                       | Shortcut                   |
| ---------------------------- | -------------------------- |
| Open, close                  | `Ctrl` + `O`, `Ctrl` + `F` |
| New window                   | `Ctrl` + `N`               |
| Previous page, next page     | `Ctrl` + `←`, `Ctrl` + `→` |
| Independent, synchronized    | `Ctrl` + `A`, `Ctrl` + `Z` |
| Fit to page, to width        | `Ctrl` + `W`, `Ctrl` + `X` |
| Change the shortcuts         | `Ctrl` + `P`               |

## Authors

- [Léo Franch](https://github.com/leofranch): product owner
- [Tristan Nogaret](https://github.com/Zanter12): developer
- [Noé Villeneuve](https://github.com/NonoL3Robot): secretary
- [Lucàs Vabre](https://github.com/LucasVbr): scrum master

The `rendu-2022` tag holds the project as it was handed in, with its Javadoc.
