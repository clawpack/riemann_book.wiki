#Installation

    git clone https://github.com/hplgit/doconce.git
    cd doconce
    pip install .

# Basic usage

Make a file called `filename.do`

Start with block like
```
TITLE: X
AUTHOR: Y
DATE: today
```

Generate notebook:
    
    doconce format ipynb myfile

Generate pdf:

    doconce format pdflatex myfile --latex_code_style=lst
    pdflatex myfile

##Markup

Code: put it in blocks like

```
!bc pycod
import math
!ec
```

Math: works just fine with $ and $$.  For other environments, probably need to use 

```
!bt
x=y
!et
```

Headings: use === on both sides.

Links:
Markdown-style links work fine for notebooks, because they just get inserted as-is to the notebook, which interprets them correctly.  But that won't work for converting with doconce to other formats; see http://hplgit.github.io/doconce/doc/pub/quickref/quickref.html and scroll down to "Hyperlinks".

##Caveats

`%matplotlib inline` is automatically put at the top of cells where you import matplotlib.
I don't know how to break text in to multiple cells if there is no code in between.

No automatic solution for getting the output (figures, etc.) that the notebook would generate into the doconce file?

Extra newline at end of each code cell

Converting to Latex and then trying to run pdflatex gave me tons of errors.