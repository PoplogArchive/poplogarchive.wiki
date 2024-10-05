Welcome to the Poplog Archive wiki. The archive itself is primarily available as a [website](https://poplogarchive.getpoplog.org).

# Origin of the Archive

This is a collection of files that was collated by Prof. Aaron Sloman over at least four decades, hosted at the [University of Birmingham's Computer Science website](https://www.birmingham.ac.uk/schools/computer-science) until July 2024, when it was ported to its own repository with permission from the University and Prof. Sloman.

The primary focus of the archive is [Poplog](https://en.wikipedia.org/wiki/Poplog), an early AI programming [IDE](https://en.wikipedia.org/wiki/Integrated_development_environment). However, we have also included two of Prof. Sloman's personal research folders that are relevant.

# Structure of the Archive

* `~axs/`: Aaron's personal research folder, originally from https://www.cs.bham.ac.uk/~axs/
* `cogaff/`: Aaron's Cognition and Affect research folder, originally from https://www.cs.bham.ac.uk/research/projects/cogaff
* [`paradigms_lectures/`](/GetPoplog/paradigms_lectures), [`popracer/`](/GetPoplog/popracer), [`Scheme`](/GetPoplog/Scheme), [`examples`](/GetPoplog/examples), ...: standalone projects that are now mastered in GitHub, extracted from https://www.cs.bham.ac.uk/research/projects/poplog.
* Everything else that was originally from https://www.cs.bham.ac.uk/research/projects/poplog.

# Plans

It is my intention to move the standalone projects, of which there are many, into GitHub under the https://github.com/GetPoplog organisation, where it is possible to invite people (including the originators) to help manage this material. So far I have proved the concept with 4 of the projects. There are approximately two dozen more to go.

Beyond that, it is my intention to add a simple packaging system to the base Poplog system that will:

 1. Allow people to dynamically pull packages from any git repository. Target date: end of August 2024.
 2. Mean that the packages can be hosted entirely in GitHub. Target date: end of year, 2024.
 3. And that the packages can be removed from the website and the distribution system. Target date: end of March 2024.

The rest of the material from https://www.cs.bham.ac.uk/research/projects/poplog is being managed in another GitHub repository. At the moment only a minority of material is being tracked. I will add to this repo step-by-step so that duplicates and obsolete material is winnowed out.

The two personal research folders (~axs & cogaff) will probably not be retained in GetPoplog, as they are thematically different. The likely long-term future is to find an alternative Git host, with agreement from the providers, or to self-host a Git service and rely on collaborators co-hosting the material.

# Management

To coordinate the website at https://poplogarchive.getpoplog.org/ with these standalone project repos, I simply clone them into the relevant place (using a [`just`](https://github.com/casey/just) recipe) and keep them up to date with another recipe. To prevent the parent git repo being confused about these sub-repos I choose to mask them out using `.gitignore`. 

Reflection: Obviously I could have used submodules but I chose not to do that, I am confident that the standalone projects deserve individual homes. But there's too much remaining material to be confident how it needs to be managed. I am only using git to manage that in order to track changes and reduce the risk of hard-to-undo command-line blunders.


# Backups

At the present time, to keep hosting costs to a minimum, the original copies that were transferred are now retained in my personal OneDrive. This is less than ideal but over time more of this material will be moved to GitHub, which is a much better long term home. 

# Current Implementation

![image](https://github.com/user-attachments/assets/1f9aa4d8-5641-4bba-88a3-8d6d90983360)


