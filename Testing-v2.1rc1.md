# Testing gammapy v2.1 release candidate

## Successes

| Name             | rc|      OS         | python version | issue |
|------------------|---|-----------------|----------------|-------|
| Régis Terrier    | 1 | MacOS 15.6      |   3.12.11      | Needed to pin python 3.12 in environment.yml |
| Kirsty Feijen    | 1 | Ubuntu 24.04.4  |   3.13.12      |        |
| Daniel Morcuende | 1 | AlmaLinux 9.7   |   3.13.12      | No issues using `gammapy-2.1rc1-environment.yml` with conda/mamba|
| Daniel Morcuende | 1 | AlmaLinux 9.7   |   3.12.12      | `uv init`, `uv add "gammapy[all]==2.1rc1"` worked fine |
| Basmala Hekal    | 1 | Ubuntu 24.04.4  |   3.11.15      | No issues |

## Failures

| Name | rc| OS | python version| issue |
|------|---|----|---------------|-------|
| Daniel Morcuende | 1 | AlmaLinux 9.7   |   3.13.12      | Tried `uv pip install "gammapy[all]==2.1rc1"` and got problems with `sherpa==4.18.0 has no usable wheels`. But I succeeded with the proper uv way |

