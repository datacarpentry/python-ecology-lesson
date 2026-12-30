---
title: Instructor Notes
---

## Install the required workshop packages

Please use the instructions in the [Setup][lesson-setup] document to perform installs. If you
encounter setup issues, please file an issue with the tags 'High-priority'.

## Checking installations

In the `episodes/files/scripts/` directory, you will find a script called
[`check_env.py`](../episodes/files/scripts/check_env.py). This checks the
functionality of the Anaconda install.

By default, Data Carpentry does not have people pull the whole repository with all the scripts and
addenda. Therefore, you, as the instructor, get to decide how you'd like to provide this script to
learners, if at all. To use this, students can navigate into `episodes/files/scripts` in the
terminal, and execute the following:

```bash
python check_env.py
```

If learners receive an `AssertionError`, it will inform you how to help them correct this
installation. Otherwise, it will tell you that the system is good to go and ready for Data
Carpentry!

## Making Plots With plotnine (`07-visualization-ggplot-python`)

This corresponds to Episode 8 in the lesson schedule
([`07-visualization-ggplot-python.md`](../episodes/07-visualization-ggplot-python.md); episode
filenames are zero-indexed starting at `00-before-we-start.md`).

Two older Jupyter plotting notebooks remain in the `learners/` directory under their legacy
`06`-series filenames from before the episodes were renumbered:

- `learners/06-visualization-ggplot-python.ipynb` (a legacy notebook using the older `ggplot`
  package rather than `plotnine`)
- `learners/06b_matplotlib_plotting.ipynb` (a supplemental notebook demonstrating Matplotlib and
  Pandas plotting)

## Data Ingest and Visualization - Matplotlib and Pandas (`08-putting-it-all-together`)

This corresponds to Episode 9 in the lesson schedule
([`08-putting-it-all-together.md`](../episodes/08-putting-it-all-together.md)).

Answers are embedded with challenges in this episode, other than *Challenge - Drawing from
distributions* (where the choice of random distribution is left to the learner) and *Challenge -
Final Plot* (for which the learner should investigate the Matplotlib plot types gallery).

Scientists often operate on mathematical equations.
Being able to use them in their graphics has a lot of added value.
Luckily, Matplotlib provides powerful tools for text control.
One of them is the ability to use LaTeX mathematical notation,
whenever text is used
(you can learn more about LaTeX math notation here: [https://en.wikibooks.org/wiki/LaTeX/Mathematics](https://en.wikibooks.org/wiki/LaTeX/Mathematics)).
To use mathematical notation, surround your text using the dollar sign ("$").

LaTeX uses the backslash character ("\\") a lot.
Since backslash has a special meaning in the Python strings,
you should replace all the LaTeX-related backslashes with two backslashes.

```python
plt.plot(t, t, 'r--', label='$y=x$')
plt.plot(t, t**2 , 'bs-', label='$y=x^2$')
plt.plot(t, (t - 5)**2 + 5 * t - 0.5, 'g^:', label='$y=(x - 5)^2 + 5  x - \\frac{1}{2}$') # note the double backslash

plt.legend(loc='upper left', shadow=True, fontsize='x-large')

# Note the double backslashes in the line below.
plt.xlabel('This is the x axis. It can also contain math such as $\\bar{x}=\\frac{\\sum_{i=1}^{n} {x}} {N}$')
plt.ylabel('This is the y axis')
plt.title('This is the figure title')

plt.show()
```

[This page][matplotlib-mathtext] contains more information.

[lesson-setup]: ../learners/setup.md
[matplotlib-mathtext]: https://matplotlib.org/stable/users/explain/text/mathtext.html



