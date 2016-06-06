# Summary

Basic info on the first Gammapy coding sprint:
* Location: [MPIK Heidelberg](https://www.mpi-hd.mpg.de/mpi/en/start/).
* Start: **Monday, June 6, 2016 at 2 pm**
* End: **Friday, June 10, 2016 at 1 pm**
* Room: Conference room in the library building #12
  (see [MPIK site map](https://www.mpi-hd.mpg.de/mpi/en/contact/access-and-site-map/), up the stairs, to the right)

If you have a questions, please email [Christoph](https://github.com/cdeil).

# About

This is an opportunity for the existing group of developers to meet and talk. We'll also do some project planning - features and timeline for 1.0, science verification, paper. Most of the time will be spent writing and discussing code in groups of two or three.

If you want to work on Gammapy-related projects (e.g. Fermi-LAT analysis, SED modeling, etc.), but not code on Gammapy directly, that's fine! Please do come and let's try to find ways to make the packages work together nicely.

If you haven't contributed to Gammapy, but would like to apply it to your science analysis or start contributing, you are welcome! It's always best if people work on code that they need for their own science work. So if Gammapy is missing some feature you want, this coding sprint is a good opportunity to make it happen, together with Python and data analysis experts. (But note that this is a coding sprint, different from the [PyGamma15](http://gammapy.github.io/PyGamma15/) workshop we did last year, which was mostly focused on presentations and tutorials, not coding.)

# Agenda

* Monday afternoon: overview and discussion
  * Christoph: Gammapy status (see below)
  * All: what are the goals for Gammapy 1.0 and the Gammapy paper?
  * All: what do you want to work on this week?
* Tuesday to Friday: work on code, tests, docs, ...

## Status summary

* Gammapy has been under development for the past 2 years. Mostly as a side project, progress has been slow, but now the project is growing and picking up speed (see [Gammapy on OpenHub](https://www.openhub.net/p/gammapy)).
* Presented several times in HESS
  * October 2015 South Africa collaboration meeting ([pdf](https://hess-confluence.desy.de/confluence/download/attachments/15306982/2015-10-14_Gammapy_SouthAfrica.pdf?version=1&modificationDate=1444836025130&api=v2&download=true))
  * April 2016 Sweden Collaboration meeting ([pdf](https://hess-confluence.desy.de/confluence/download/attachments/17279122/gammapy_presentation_vaexjoe.pdf?version=1&modificationDate=1461221873997&api=v2&download=true))
* Presented a few times in CTA-DATA
  * April 2016 - IACT DL3 meeting (not just CTA, but all participants were CTA members) ([pdf](https://github.com/open-gamma-ray-astro/2016-04_IACT_DL3_Meeting/blob/master/presentations/2016-04_IACT_DL3_Meeting_Deil_Gammapy.pdf))
  * May 2016 - CTA collaboration meeting ([pdf](https://www.cta-observatory.org/indico/contributionDisplay.py?contribId=66&sessionId=10&confId=1046))
  * Hasn't been announced CTA-PHYS (because we don't have much useful stuff for CTA science simulations yet)
* This is our first coding sprint (all Gammapy devs and HESS people).
* https://gammapy.readthedocs.io/en/latest/changelog.html#april-20-2016

## Next steps 

* A second coding sprint at MPIK July 4 - 8 (see preliminary info [here](https://github.com/gammapy/gammapy/wiki/PyGamma-coding-sprint-2))
* Gammapy 0.5 release July 7 (see [Trello board](https://trello.com/b/AKj5rA7Q/gammapy-0-5), [Github milestone](https://github.com/gammapy/gammapy/milestones/0.5)):
  * Basis for [Gamma 2016 conference poster on Gammapy](https://github.com/gammapy/gamma2016-gammapy-poster)
  * Basis for "final" [HESS X-check task](https://hess-confluence.desy.de/confluence/display/HESS/Cross-checks+of+HESS+analysis+with+open+source+tools)
  * Major goal (tbd): solid "classical analysis". Be able to reproduce HGPS maps and catalog from event lists?
  * Major goal (tbd): good "getting started" guide and example IPython notebooks (using HESS DL3 DR as example files)
  * Is this a goal? Have useful stuff for CTA science simulation?
* Gammapy 1.0
  * See [Trello board](https://trello.com/b/sOVM8Wr4/gammapy-1-0), [Github milestone](https://github.com/gammapy/gammapy/milestones/1.0)
* Gammapy paper
  * See [Trello board](https://trello.com/b/WeHIlS2u/gammapy-paper)

## What to work on this week?

* Work out big-picture code organisation (which sub-packages we have and how they relate)
* Work out analysis chain patterns (how to configure analyses, run them, process many observations)
* 1D spectral analysis (fully integrate hspec, energy-dependent alpha)
* Stacked image analysis (PSF, Bg modeling, exposure)
* Testing against HESS software
* Documentation
* Time series analysis (Helen)
* ... what do you want to work on?

## Planning

If we want, we can use Github issues or Trello to plan the work (but we don't have to):

* High-level: https://trello.com/gammapy
* Detailed: https://github.com/gammapy/gammapy/milestones/PyGamma1


# Summary

TODO: write up summary of discussions and work at this coding sprint.

# Logistics

There's some information on busses and accomodations [here](http://gammapy.github.io/PyGamma15/#join).
If you'd like to stay in the MPIK guest house or have any questions, please email [Christoph](https://github.com/cdeil).


# Participants

TODO: add group photo

1. Helen Poon (MPIK, Heidelberg)
1. Lea Jouvin (APC, Paris)
1. Axel Donath (MPIK, Heidelberg)
1. Christoph Deil (MPIK, Heidelberg)
1. Johannes King (MPIK, Heidelberg)
1. Julien Lefaucheur (LUTH, Paris)
1. Regis Terrier (APC, Paris)

