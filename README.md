# Restaurant-Menu-Calculator
# MenuFacture

A simple web mini-app built with HTML and JavaScript that lets users pick a starter (**Entrée**), main dish (**Plat principal**), and dessert (**Dessert**), then generates an itemized bill and total in a read-only `<textarea>` when clicking **Facture**.

## Features

* Dropdown menus (`<select>`) for **Entrée**, **Plat principal**, and **Dessert** with a `--Choisir--` default option (`0` DT)
* Automatic skipping of unselected items (`prix > 0`) when building the receipt lines
* Itemized receipt formatting with total calculation in `DT` displayed inside a `<textarea>`

## How to Run

1. Save the code as `index.html`.
2. Open `index.html` in any web browser (or run it via VS Code Live Server).
3. Select items from the dropdowns and click **Facture** to view the total.

## Project Structure

* `index.html` — Contains the page markup, menu dropdowns, **Facture** button, output `<textarea>`, and inline JavaScript (`ajouterLigne` and `calculerFacture`).
