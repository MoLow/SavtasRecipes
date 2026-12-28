# Fix sweet potato casserole (issue #164)

- Issue: scan upside down, ingredients unrelated to the image, instructions were a placeholder about a "shopping list".
- Rotated the scan 180° with `pipeline/src/skills/rotate-cli.ts`; visually confirmed it reads correctly.
- Manually rewrote ingredients/instructions/description/ocrRawText in `data/recipes/5a36b4b9-68ac-4078-a7c2-d9fd87ba3a90.json` from the scan and the issue's transcription (4 sweet potatoes, 3/4 carrots, salt + pep, 3 tsp oil, 1 cup water; put in casserole, apples + prunes, 2 1/2 qt baking dish (unclear), 1/2 cup brown sugar).
- Left uncertain: carrot unit, the "2 1/2 qt bake ???" line, and the illustration (not regenerated).
