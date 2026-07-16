# Back to Being × Analogue: partnership pitch

Een sponsor-/partnervoorstel voor **Analogue** (Amsterdamse analoge camerawinkel, Zeedijk 80). Statische HTML/CSS/JS, geen build, geen dependencies. Zelfde visuele taal als de Figma- en n8n-decks.

## De kern

Analogue en Back to Being komen van tegenovergestelde kanten op hetzelfde woord uit: *present*. "Take your time" en "back to being" zijn dezelfde zin. Het voorstel: we filmen The Walk (120 km Camino, drie founders die bouwen met AI-agents) op **film**, met Analogue's camera's, tot een **minidocumentaire** en een **fotoboekje**. Analogue krijgt credit als fotografiepartner, het boekje en een pop-up expositie op de Zeedijk.

## Slide-structuur (9 slides)

1. Cover (back to being × analogue)
2. Thesis: being busy isn't being present
3. What we do: the world as our office (The Walk + AI-agents + route)
4. Where Analogue comes in: six days, shot on film (documentaire + boek)
5. The match: same idea, opposite directions
6. Why MIND: MIND is the whole point
7. The ask: cameras + film, liefst te houden
8. The proposal: twee tiers (The loan / The partner)
9. Close: take your time, so will we

## Aanpassen

- **Copy:** in de `<section class="slide ...">` blokken in `index.html`.
- **De ask (aantal camera's, film, tiers):** slides 7 en 8. Nu ingevuld als drie camera's (een per founder). Pas aan zodra de mail met de concrete vraag rond is.
- **Sponsorlijst (slide 7):** nu `Watermelon, Remote, Helloprint, n8n en Wispr Flow`. Voeg toe/haal weg naar gelang wie bevestigd is.
- **Accentkleur (Analogue):** `--analog: #D9A441` (warme film-amber) bovenin het `<style>`-blok.
- **Logo van Analogue:** nu als wordmark ("analogue") gezet; vervang door hun eigen logo als je dat hebt.

## Openen

Dubbelklik `index.html`, of `python -m http.server 4173` en open `http://localhost:4173`. Pijltjes / spatie / swipe om te navigeren.

## PDF exporteren

Chrome: `Ctrl+P` → Opslaan als PDF → Liggend → Marges: Geen → Achtergronden: Aan. De print-styling zet elke slide op 1280x720 op een eigen pagina.
