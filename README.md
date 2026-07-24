> [!IMPORTANT]
> This fork of the main IMPACT World+ code is used to create files that only include AWARE as impact category.
> For the original file please see the upstream branch at [https://github.com/CIRAIG/IWP_Reborn](https://github.com/CIRAIG/IWP_Reborn)

## What's the goal of this branch?
Exporting AWARE2.0 as provided by IMPACT World+ for SimaPro and openLCA. The other contexts (brightway, exiobase, ecoinvent,...) for which data is exported in the original IMPACT World+ repository are not considered here, since for these AWARE is not regionalized.

## Get started
To get started, create a fork or download the code of this branch, set up a Python 3.11 environment, and then follow the Tutorial.ipynb jupyter notebook. You will need the source database from IW+ (SQL database) which is downloadable here: https://doi.org/10.5281/zenodo.18892673. This is version 2.2.1 of IW+.

> Note that this code could also run with some other versions of the packages specified in requirements.txt. However, the versions reported there have been proven to work out.

## Authors of upstream repository
- Maxime Agez (maxime.agez@polymtl.ca)
- Elliot Muller (elliot.muller@polymtl.ca)

## Author of this fork
- Georg Seitfudem