# Noël 2026

Tirage au sort des cadeaux pour cinq personnes, en une seule page statique (`index.html`), publiée avec GitHub Pages.

1. Ouvrir la page, vérifier les cinq prénoms, puis « Tirer au sort ».
2. Toucher chaque forme : envoyer le lien par mail (« Envoyer le lien »), et le code à 6 chiffres affiché par SMS.
3. La personne ouvre le lien, voit la ronde, tape son code et découvre à qui elle offre.

Le nom à découvrir est chiffré (AES-GCM, clé tirée du code) : sans le code, le lien ne le révèle pas. Les prénoms de la ronde, eux, sont seulement brouillés. Le tirage et les codes restent dans le navigateur qui a fait le tirage. Aucun serveur, aucun compte.

Les prénoms se changent dans `SAMPLE`, les formes et les couleurs dans `COLORS` et `FORMS`, au début du script de `index.html`.
