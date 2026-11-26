# Roompano Agent Skills

Two skills for estate agents and photographers working on property listings, in French and English. Both work from a written description when no image input is available.

**Listing Photo Prep** turns a room description or a set of photos into a shot list, selects an edit, and reviews a staged photo before publishing it.

**Virtual Staging Disclosure** checks the caption, listing text and image markup of a staged listing, then rewrites the wording so the buyer is told the image was digitally modified.

## Install

```sh
npx skills add TJLDC/roompano-skills --skill roompano-listing-photo-prep
npx skills add TJLDC/roompano-skills --skill roompano-virtual-staging-disclosure
```

## Example prompts

> I have three phone photos of a dark, unfurnished bedroom. Help me decide which photo to use, what to reshoot, and how to disclose the virtual staging on the listing.

> My listing says "Appartement lumineux et meublé". The furniture and the sky were generated. Rewrite the photo caption and the description line so it is clear the images were staged.

The agent can provide both checklists on its own. Use the browser workspace for image generation. [Roompano](https://roompano.com/en) · [Roompano France](https://roompano.com/fr)
