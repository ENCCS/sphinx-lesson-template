# ENCCS lesson template

An empty ENCCS lesson built with Sphinx. Start a new lesson from it with "Use this template" on GitHub.

## Show the lesson in the ENCCS Lesson Library

Once the lesson's site is published with GitHub Pages, add the topic `enccs-lesson` to its repository. Within a day the lesson appears on https://enccs.se/lessons/, with the title and introduction of its own site. Topics for its subject and level set the card's badges:

```bash
gh repo edit ENCCS/my-lesson --add-topic enccs-lesson --add-topic gpu-programming --add-topic beginner
```

- Subjects (one or two): `ai`, `basics-of-hpc`, `computational-fluid-dynamics`, `cpu-programming`, `electronic-structure-calculations`, `gpu-programming`, `high-level-language-programming`, `hpc`, `instructor-training`, `molecular-dynamics`, `plasma-physics`, `programming-tools`, `quantum-computing`.
- Level: `beginner`, `intermediate` or `advanced`.
- Maturity: `beta` until the lesson has been taught at an event, or `alpha` while it is a work in progress; no maturity topic once it has been taught.

Topics can also be set on the repository's page on GitHub, with the gear next to "About". Removing `enccs-lesson` takes the lesson out of the library again.
