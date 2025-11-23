## Introduction and Scope

The documentation provided here is for a general audience of Python users. Whether you're starting to write code in Python yourself, just want to use someone else's program, or anything in between, I aim to answer your questions.

Specifically, you will be empowered to:

* Learn specifics about how the general process above applies to Python specifically;
* Obtain and set up tools used for installing Python code, and understand what they do and how they work;
* Understand how to navigate the PyPI website to research packages, as well as how to use PyPI directly with Python installation tools;
* Understand installation instructions in Python project READMEs on GitHub (and similar sites such as GitLab, Codeberg etc.);
* Adjust those instructions to your personal circumstances as necessary;
* Choose between different ways to obtain and install Python code, when multiple methods are available;
* (*specifically if you also program in Python*) Distinguish between *applications* and *libraries*, and make sensible choices depending on your planned use of the code.

However, keep in mind a few caveats:

1. Generally, you will be expected to know [how to install and run Python](https://wiki.python.org/moin/BeginnersGuide) on your system. (There are some complications involved in maintaining multiple versions of Python on the same system, which will be discussed here, for those who need it.)

1. Generally, you will be expected to know how to use a [command line](https://en.wikipedia.org/wiki/Command-line_interface) on your system. You should especially make sure that you understand the concept of a [current working directory](https://stackoverflow.com/questions/45591428) ([also](https://en.wikipedia.org/wiki%28Working_directory%29) and the [`PATH` environment variable](https://en.wikipedia.org/wiki/PATH_%28variable%29).

1. This documentation does *not* cover the needs of *developers*. That is: if you already program in Python and are interested in becoming a developer, please start with the [Python Packaging User Guide](https://packaging.python.org/en/latest/), which is maintained by the [Python Packaging Authority](https://www.pypa.io/en/latest/) (which is *not* actually intended to be an authoritative or governing body; the name is an old in-joke).

1. This documentation is *specific* to projects where the main part of the code is written in Python, or which are distributed using Python-specific distribution systems, such as [PyPI](https://pypi.org/).

1. This documentation cannot help you with *fixing a problem* in Python code, whether it's [your own](https://ericlippert.com/2014/03/05/how-to-debug-small-programs/) or [someone else's](https://duckduckgo.com/?q=how+to+write+a+bug+report).

## Basic concepts and definitions

When developers share their code with the world (by "developer", I mean a programmer who is trying to share code like this, instead of just writing it for personal use), and users start using it, this involves some kind of *system* for "packaging" and "distribution". There are (up to) five basic steps in the process:

* **Packaging** — the developer creates an archive file, self-extracting installer, or some other sort of *package* that contains the needed code and data files. Depending on the system, this might include everything needed for the program to run; or it may try to use some combination of *dependencies* that are either already on the user's computer, or separately obtained during installation.

* **Distribution** — the developer makes the package available to users, by uploading it somewhere (which may involve special tools, depending on the "somewhere"). **Or**, the developer shares the code in a more direct way — for example, by publishing it on GitHub, such that each file is separately available.

* **Retrieval** — the user obtains the distributed file(s), either directly or by using an installer tool that downloads them automatically (and may also *find* them automatically, depending on the distribution method).

* **Installation** — multiple distributed files, or files extracted from a package archive, are copied onto the user's computer, in appropriate places, so that different parts of the program can find each other and so that the user's system can find the program (and make it easy to access). Some home computers are set up with multiple user accounts; typically a user will have to choose whether to install a program for personal use (a "user installation"), or for everyone who has access to the computer (a "system installation").

* **Compilation**, or **building** — the developer's code is converted into instructions directly usable either by the user's computer, or by an existing program on the user's computer. *Depending on the system, this can happen at any point* in the process — from "before packaging" to "after installation" and everything in between (or not at all).

## Topics

### Tutorials

* Installing a test package using Pipx

### How-to Guides

* How to Choose and Obtain Python Installation Tools

* How (and Why) to Control the Installation Location

* How to `pip install`, Even if you Aren't Using Pip

* Using [PyPI](https://pypi.org/) for ~~Fun and Profit~~ Research and Security

### Explanation

* How Python's packaging systems work

* About Virtual Environments

* Understanding Wheels, Source Distributions ("sdists") and Source Trees

* Understanding Applications and Libraries

* PyPI: its Purpose and History

* FAQ for [PEP 668](https://peps.python.org/pep-0668/) and "Externally Managed Environments"

### Reference

* Common Python packaging tools and their purposes