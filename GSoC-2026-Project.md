# Gammapy

Gammapy is a community-developed, open-source Python package for gamma-ray astronomy built on Numpy, Scipy and Astropy. It is the core library for the CTAO Science Tools but can also be used to analyse data from existing imaging atmospheric Cherenkov telescopes (IACTs), such as H.E.S.S., MAGIC and VERITAS. It also provides some support for Fermi-LAT and HAWC data analysis.

We offer one project for the GSoC 2026.

Gammapy will participate as a sub-organization of [NumFOCUS](http://numfocus.org/) for the [Google Summer of Code 2026](https://summerofcode.withgoogle.com/). 

## A note to potential candidates

Several people have expressed interest in our GSoC project, though only one candidate will ultimately be selected by the GSoC committee.

We encourage candidates to make a first contribution. To do so:
- Engage in preliminary discussions with the mentors, on slack or via GitHub issues
- Familiarise yourself with the [Developer Guide](https://docs.gammapy.org/2.0.1/development/index.html) to make sure PRs comply with our coding standards and style
- Comment on an issue (ideally labeled package-novice) to express your interest, and propose an approach.
We discourage direct PR submission. If you want to propose new ideas, create an issue to discuss them first.

AI-assisted contributions are acceptable, provided that:
- you carefully verified the code and are able to discuss it
- all development guidelines are observed (e.g., pre-commit checks, docstrings style,  etc).

You will have to submit a proposal to GSoC 2026. We have drafted the contours of a contribution below. You can ask mentors for clarification or guidance in the process.

- Note: you can ask for access to gammapy's slack channel, see https://gammapy.org/contact.html 

# Serialisation of Map and Model classes into ASDF format

## Project description

**Aim: This projects aims at adding ASDF format serialization of `Map` and `Model` classes**

Gammapy is built on a the `Map` framework [(see documentation)](https://docs.gammapy.org/2.0.1/user-guide/maps/index.html) which allow to represent pixelized N-dimension data with at least two spatial dimensions representing coordinates on a sphere (e.g. an image in celestial coordinates). For now, `Map` serialization is performed following the gamma-astro-data-format [specifications](https://gamma-astro-data-formats.readthedocs.io/en/v0.3/skymaps/index.html), Dataset objects are serialized as several FITS HDUs in a given file. List of Dataset objects (or `Datasets`) are serialized as yaml file with FITS filenames. This is not ideal as this introduces a diversity of formats, and proper metadata serialization within FITS is cumbersome.

The [asdf format](https://www.asdf-format.org/en/latest/overview.html) would alleviate some of these difficulties and gammapy should provide a way to serialize its products in ASDF.

## The details 

* Project size: 350 hours
* Requirements: Experience with python
* Difficulty: medium to high
* Mentors: Regis Terrier ([registerrier](https://github.com/registerrier)) and Kirsty Feijen ([Astro-Kirsty](https://github.com/Astro-Kirsty))
* Related repo issue: https://github.com/gammapy/gammapy/issues/5709


## Project milestones

### Setup and community Bonding Period

* Familiarize yourself with gammapy data structures and development environment.
* Familiarize yourself with asdf extensions, Converters and schemas.

### First evaluation: Implement ASDF serialization for `Maps`

Write Converters, schemas and associated tests for `MapAxis`, `MapAxes`.
* Write Converters, schemas and associated tests for `Geom` classes.

### Final evaluation

* Write Converters, schemas and associated tests for `Map` classes.
* Write Converters, schemas and associated tests for `MapDataset` classes.
* Write Converters, schemas and associated tests for `Datasets` class.
* Finally, addition of converters for `Model` objects could be explored.

## AI guidelines

We recognise that artificial intelligence (AI) is a modern tool in many aspects of the world and acknowledge its wide use within software development.

Any use of AI tools should be disclosed through out the project either for the contributor application or code creation. Of course it is of upmost importance that you understand the output of any AI tool, especially each part of the code produced. 

We advise you to look over the guidelines for this year GSoC found [here](https://docs.google.com/document/d/1t9GcIBnNXPNO6klRQvU8pL8-uV6afzLo6JUAM299suA/edit?tab=t.0#heading=h.tgbr0z4x9eg5).

### Notes

Contributors are encouraged to get in contact early with the mentors from the gammapy project, especially to discuss the project.
