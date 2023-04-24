# Some details about how the repository is organized

- `main` branch: for big milestones; big drafts.
- `draft` branch: for smaller but still important drafts.
- There is a larger book project but there are also smaller empirical chapters that are treated like separate academic articles. That is, you can think of the `chapter_*` folders as project submodules.
- `assets/` folders are for any important assets needed for either the project or the individual chapter.
- `code/` contains the R, Python, and Quarto code used to generate either a chapter for the larger project or for the submodule'd paper.
- `prr` is a shortcut I am using to refer to a pre-registered report. These are where I basically write entire drafts of a chapter, but instead of using the "real data", I am relying on "simulated data" to defend various choices in my research design and analytic pipelines before I have "peaked" at any of my data. It is a popular approach to reducing problems with people making shady choices to engage in "p-hacking" and other forms of dishonesty.

# What am I looking at in the repository?

`_book/`: This is a folder that contains the output of the `Quarto` book project. Once the whole book project is compiled with the `quarto render` command, you'll find the resulting pdf document here.

`_extensions/`: I rely on a number of `Quarto` extensions to help with the presentation of the outputs. Here this is an extension created by NMFS OpenScience that creates a book title page for a `Quarto` book project. Information on the extension can be found [here](https://github.com/nmfs-opensci).

`assets/`: 
- `theory_diagram.qmd`: a `Quarto` diagram using `mermaid` to generate the primary diagram I will use throughout the project to visualize the theory I am putting forth and testing in this project.

`chapter_2/`:
- `assets/`: Assets for my second chapter, first empirical chapter.
- `code/`:
    - `prr/`: The code used for the pre-registered report for chapter 2.
        - `study_1`: The code used to collect, manage, and analyze the data for the experiment used in the chapter.
        - `study_2`: The code used to collect, manage, and analyze the data from the computer vision components of the chapter.
        - `chapter_2.qmd`: The code to produce the write-up of the chapter.
        - `chapter_2_appendix.qmd`: The code to produce the write-up of the appendix section of the chapter.
- `drafts/`:
    - `prr/`:
        - `color_influence_pre-reg_anon.pdf`: A pdf draft of the pre-registered report for the chapter. Produced by [this file](https://github.com/DamonCharlesRoberts/dissertation/blob/draft/chapter_2/code/prr/color_influence_pre-reg_anon.qmd)
        - `si_color_influence_pre-reg_anon.pdf`: A pdf draft of the appendix for the pre-registered report for the chapter. Produced by [this file](https://github.com/DamonCharlesRoberts/dissertation/blob/draft/chapter_2/code/prr/si_color_influence_pre-reg_anon.qmd)

`chapter_3/`:
- `code/`:
    - `prr/`:
        - `_extensions/andrewheiss`: Quarto extension used for formatting the pre-registered report.
        - `visualInfluenceOnDeliberationPRR.qmd`: The code used to produce the write-up for the pre-registered report for the chapter.
    - `chapter_3.qmd`: The code used to produce the write-up for the chapter.
- `drafts/`:
    - `prr/`:
        - `visualInfluenceOnDeliberationPRR.pdf`: The pdf file of the write-up for the pre-registered report for the chapter.
 
`chapter_4/`:
- `code/`:
    - `chapter_4.qmd`: The code used to produce the write-up for the chapter.

`chapter_5/`:
- `code/`:
   - `chapter_5.qmd`: The code used to produce the write-up for the chapter.

`front_matter/`:
- `assets/`:
    - `cover.jpeg`: A background image for the title page of the project. The result of [this script](https://github.com/DamonCharlesRoberts/dissertation/blob/draft/front_matter/code/cover.py).
- `code/`:
    - `cover.py`: A python script to produce a background image for the title page of the project.
    - `helper.py`: A python script with functions used in [the `cover.py` file](https://github.com/DamonCharlesRoberts/dissertation/blob/draft/front_matter/code/cover.py)

`prospectus/`: Contains all of the stuff for my dissertation prospectus.

`renv/`: Contains the R libraries and dependencies for this project.

`.Rprofile`: Activates the `renv/` environment on R terminal start.

`.bashrc`: Need to manually execute to start `poetry` environment before starting python terminal instance. Can do this by opening a `bash` terminal when pointing to this repo's directory and typing `source .bashrc`.

`.gitattributes`: Specify some attributes for the repository's detection of languages and reporting on which languages, and in what proportion, I am using.

`.gitignore`: Tells github to not version control particular files.

`QTDublinIrish.otf`: Downloads the QTDublinIrish font for the title page.

`_quarto.yml`: defines project wide settings for when Quarto renders the book. Specifies things like the author and name of the book, sets the title page, specifies the chapter files to be rendered for the book, etc.

`_index.qmd`: The introductory chapter of the project.

`poetry.lock`: Contains a list of the python packages and their versions used for this project.

`preface.tex`: A $\latex$ file for the acknowledgements page on the book.

`prospectus.zip`: A zip file of my dissertation prospectus.

`pyproject.toml`: A toml file with settings for the `poetry` environment.

`readme.md`: The repository's main landing page.

`references.qmd`: The references page for the document.

`renv.lock`: Details the R packages, and their versions, used in this project.

