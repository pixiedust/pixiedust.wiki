
## Q: How do I use the freshest Pixiedust code on [IBM Data Science Experience](https://datascience.ibm.com)?
A: `!pip install git+https://github.com/ibm-watson-data-lab/pixiedust@master#egg=pixiedust --upgrade`

## Q: How do I debug Pixiedust?
A: in display: `display(df, debug="true")` and/or `%pixiedustLog -l debug -m 10` (where 10 is # of lines to show)