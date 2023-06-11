# Reporting of v1.1 Release Candidate

If you successfully install and test a release candidate, please add your name to the Success table. If you have a problem, use the Failures table, report it in the [Gammapy bug tracker](https://github.com/gammapy/gammapy/issues), and add the issue number(s) in the "Issue" column. You can get the info on the system / Python version from `gammapy info`.

This release comes with a prototype backend for multiprocessing using ray. You can test it after installing it with `pip install ray`.

## Successes

| Name (real or Github)         | RC# | Python version(s) | OS                | Issue(s)          | 
|-------------------------------|-----|-------------------|-------------------|-------------------|
| Régis Terrier                 | 1   | 3.9               | MacOS (13.3)      | None              |
| Kirsty Feijen                 | 1   | 3.9               | Ubuntu (22.04.2)  | None              |
| Axel Donath                   | 1   | 3.9.16            | MacOS (11.6) M1   | None              |

## Failures

| Name (real or Github)         | RC# | Python version(s) | OS                | Issue(s)          |
|-------------------------------|-----|-------------------|-------------------|-------------------|
|  Atreyee Sinha                | 1   | 3.9               | MacOS (12.2)      | Mamba environment not resolved after hours                  |