## Welcome to the **Wiki page** of _X-ray Astronomy Pythonic Data Processing_!
These wiki pages are created to serve as the documentation for this repository. That includes the scientific background, the purpose and goal of this project, description on the contents of this repository, and most importantly a user guide on how to use the source code. Each topic will be elaborated in seperate pages as shown in the [_List of Contents_](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#list-of-contents) below.

As implied in the repository's name, users are expected to be familiar with **X-ray astronomy** and observational astronomy at the very least. If you're new but interested into this subdiscipline, [_Exploring the X-ray Universe_](https://doi.org/10.1017/CBO9780511781513) by Frederick D. Seward and Philip A. Charles is a good book to start from, assuming you have solid grasp in the fundamentals of astronomy beforehand (_FYI: during their undergraduate study, the developers' supervisor used this book to teach them X-ray astronomy_ 😆). You can also visit NASA [HEASARC's Resources for Scientists](https://heasarc.gsfc.nasa.gov/docs/heasarc/resources.html) for further supplementary materials.


# **List of Contents**
1. [Home page](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki)
   1. [List of Contents](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#list-of-contents)
   2. [Quick Start](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Home/_edit#quick-start)
   3. [Background Story](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#background-story)
2. [Glossary](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Glossary)
3. Introduction (TBA)
4. Prerequisites (TBA)
5. User Guide (TBA)


# **Quick Start**
* Each Jupyter notebook (IPYNB) file is dedicated to one X-ray mission. Each mission may have more than one instrument and may support multiple observation modes (see https://heasarc.gsfc.nasa.gov/docs/observatories.html and their respective official page for more details). The pipeline codes here, however, may not _yet_ support all the instruments and/or modes available. **Users are obligated to check the compatibility between what the pipeline supports and their scientific needs.**
* The pipeline code heavily utilizes astronomy-oriented Python packages (and its dependencies), such as [``astropy``](https://www.astropy.org/) (for basic astronomical functions and data manipulation), [``Stingray``](https://docs.stingray.science/) (for advanced light curve corrections), and [``heasoftpy``](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/heasoftpy/) (official Python interface to [HEASoft](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/) [FTOOLS](https://heasarc.gsfc.nasa.gov/docs/software/ftools/ftools_menu.html); for high-level mission-specific data processing). Users may need to install these packages and HEASoft in their working space beforehand.
* The pipeline code was created in the [SciServer](https://apps.sciserver.org/) cloud environment using the ``HEASARC`` image container. Thus, data access and file management are _currently_ hardcoded for the SciServer storage environment. Usage in SciServer (either interactive or asynchronous) cloud computing should work well. Nevertheless, **users are still implored to reassess and modify the downloaded source code to suit their own working space and scientific goals.**
* Although the goal of the pipeline is to ease the needs of data processing, users are **strongly advised to understand the workings** behind each step of the pipeline (_please read the corresponding package/software's documentation!_) to be able to correctly customize the code when in need.


# **Background Story**
The story began when the developer was in his final year of undergraduate study in Astronomy. As you might've guessed, the topic of his capstone project is computational X-ray astrophysics. To be precise, his goal was to deduce the geomtery of two AGN's coronae based on the observational data from XMM-Newton and NuSTAR. Obviously, processing the raw data into scientific data products is a must. But he was a newbie and had to spend 5 months to learn the scientific softwares by himself and build a program –from that softwares– just to process the data correctly (_he still had to analyze and model the data after that..._). It was ~quite~ a pain in the ~ass~ head, of course. Not wanting his juniors to suffer the same predicament when taking similar topics, he decided to share his codes and thus the repository was born~