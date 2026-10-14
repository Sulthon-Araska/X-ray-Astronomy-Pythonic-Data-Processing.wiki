# Welcome to the **Wiki page**!
These wiki pages are created to serve as the documentation for this repository. That includes the scientific background, the purpose and goal of this project, a description of the contents of this repository, and –most importantly– a user guide on how to use the source code. Each topic will be elaborated in separate pages as shown in the [_List of Contents_](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#list-of-contents) below.

As implied in the repository's name, users are expected to be familiar with **X-ray astronomy** (observational astronomy at the very least) and **Python programming**. If you're new but interested in this subdiscipline, [_Exploring the X-ray Universe_](https://doi.org/10.1017/CBO9780511781513) by Frederick D. Seward and Philip A. Charles is a good book to start with (_FYI: during their undergraduate study, the developers' supervisor used this book to teach them X-ray astronomy_ 😆). You can also visit NASA [HEASARC's Resources for Scientists](https://heasarc.gsfc.nasa.gov/docs/heasarc/resources.html) for further supplementary materials. Once you have grasped the fundamentals of X-ray astronomy, the next step would be to get to know X-ray space telescopes/missions and their data. Thankfully, NASA HEASARC has created a "[cookbook](https://heasarc.gsfc.nasa.gov/docs/cookbook/)" for this, which you might want to read. There, you will be introduced to the data characteristics of each mission and several scientific software packages commonly used in high-energy astrophysics research.

<br>

# **List of Contents**
1. [Home page](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki)
   1. [List of Contents](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#list-of-contents)
   2. [Scientific Purpose](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#scientific-purpose)
   3. [Quick Start](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#quick-start)
   4. [Background Story](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki#background-story)
2. [Glossary](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Glossary)
3. [Getting Started](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Getting-Started)
   1. [Requirements](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Getting-Started#requirements)
   2. [Repository Contents](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Getting-Started#repository-contents)
   3. [Basic Use](https://github.com/Sulthon-Araska/X-ray-Astronomy-Pythonic-Data-Processing/wiki/Getting-Started#basic-use)
4. User Guide (TBA)

<br>

# **Scientific Purpose**
The table below details what the pipeline programs in this repository do and don't.
| ✅ **DOES** | ❌ **DOES NOT** |
| --- | --- |
| Assemble commands from modular software package into a cohesive ready-to-use framework | Replace the official scientific analysis software |
| Streamline the process of transforming raw data into high-level scientific products | Produce standardized pipeline products (_refer to [HEASARC Data Archive](https://heasarc.gsfc.nasa.gov/FTP/)_) |
| Provide examples on how to safely manipulate observational data of a specific mission using Python | Guarantee scientific validity of the data products created |

<br>

# **Quick Start**
> **Disclaimer!** This is a recap of the content of this repository, intended for those who have already read the _Prerequisites_ and _User Guide_ and need a quick review.
* Each Jupyter notebook (IPYNB) file is dedicated to one X-ray mission. Each mission may have more than one instrument and may support multiple observation modes (see https://heasarc.gsfc.nasa.gov/docs/observatories.html and their respective official page for more details). The pipeline codes here, however, may not _yet_ support all the instruments and/or modes available. **Users are obligated to check the compatibility between what the pipeline supports and their scientific needs.**
* The pipeline code heavily utilizes astronomy-oriented Python packages (and its dependencies), such as [``astropy``](https://www.astropy.org/) (for basic astronomical functions and data manipulation), [``Stingray``](https://docs.stingray.science/) (for advanced light curve corrections), and [``heasoftpy``](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/heasoftpy/) (official Python interface to [HEASoft](https://heasarc.gsfc.nasa.gov/docs/software/lheasoft/) [FTOOLS](https://heasarc.gsfc.nasa.gov/docs/software/ftools/ftools_menu.html); for high-level mission-specific data processing). Users may need to install these packages and HEASoft in their working space beforehand.
* The pipeline code was created in the [SciServer](https://apps.sciserver.org/) cloud environment using the ``HEASARC`` image container. Thus, data access and file management are _currently_ hardcoded for the SciServer storage environment. Usage in SciServer (either interactive or asynchronous) cloud computing should work well. Nevertheless, **users are still implored to reassess and modify the downloaded source code to suit their own working space and scientific goals.**
* Regardless of the purpose, users are **strongly advised to understand the workings** behind each step of the pipeline (_please read the corresponding package/software's documentation!_) to be able to correctly customize the code when in need.

<br>

# **Background Story**
The story began when the developer was in his final year of undergraduate study in Astronomy. As you might've guessed, the topic of his capstone project is computational X-ray astrophysics. To be precise, his goal was to deduce the geometry of two AGN coronae based on the observational data from XMM-Newton and NuSTAR. Obviously, processing the raw data into scientific products (images, light curves, spectra) is a must. But he was a newbie and had to spend 5 months learning the scientific software by himself and build a program from it so he could process the data correctly (_he still had to analyze and model the data after that..._). It was ~quite~ a pain in the ~ass~ head, of course. Not wanting his juniors to suffer the same predicament when taking similar topics, he decided to share his code, and thus the repository was born.

<br>