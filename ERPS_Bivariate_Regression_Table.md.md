### Generate a sorted list of unadjusted Odds or Risk Ratios for a group of exposures
This example follows the recommended practice of writing a Python function to perform one or more data tasks and storing that function along with any necessary package imports in a .PY file. The function is then executed from Classic Analysis using a small number of Python commands that may be saved in a .PGM7 file.<br><br>
This example reads the Survey_Final dataset from the Salmonellosis project that is packaged with Epi Info 7. Variable Groups in Epi Info forms are converted behind 
the scenes into Python lists. So the Salmonellosis form's Group_PicnicFoodsEaten Group is available as a Python list and is used to execute a function in a .PY file to produce a list of either Odds Ratios or Risk Ratios, with confidence limits, sorted by descending ratio estimate.<br><br>
The .PY file relies on the epiinfo Python package, which can be downloaded from its <a href="https://github.com/Epi-Info/Epi-Info-Python-Package">GitHub Repository</a>. See the repository's README for installation instructions 
and details about the package.<br><br>
This page contains two examples. The first uses logistic regression to produce a list of Odds Ratios. The second uses log-binomial regression to produce a list 
of Risk Ratios.<br><br>
These two PGM7s are nearly identical. They import a function from different PY files, which are also nearly identical. For each PGM7:<br>
* Edit the READ statement to point to your data source.
* Edit the PYTHONPATH value to point to your local installation of Python.
* The value in sys.path.append is a full path to a folder.
   * In these examples, that folder contains the sub-folder EI_bivariate_regression.
   * The EI_bivariate_regression folder contains the files EI_bivariate_logistic_regression.py, and EI_bivariate_logbinomial_regression.py.
   * (These are the period.separated values in the final import statement.)
   * EI_bivariate_logistic_regression.py and EI_bivariate_logbinomial_regression.py each have a generate_regression_results_html function.
* The outcome variable in these examples is "Ill".
* Group_PicnicFoodsEaten is a list of exposure variables whose bivariate associations with the outcome will be tested with Odds or Risk Ratios.
* The final line of these .PGM7s execute that function.<br>

<b>The .PGM7 for Odds Ratios</b><br>
```
READ {config:Salmonellosis.prj}:Survey_Final
PYTHON PYTHONPATH="C:\Path\to\Python\exe\python" DATASET="saldata"
>>> import sys
>>> sys.path.append("C:\\Path\\Python")
>>> from EI_bivariate_regression.EI_bivariate_logistic_regression import generate_regression_results_html
>>> generate_regression_results_html(saldata, 'Ill', Group_PicnicFoodsEaten)
END-PYTHON
```
<br><b>EI_bivariate_logistic_regression.PY</b><br><br>
This is the function that is executed with the above PGM7 code. Save this code in a file named EI_bivariate_logistic_regression.py and edit the PGM7 to import the generate_regression_results_html function from the file's location.
```
from epiinfo.LogisticRegression import *
from operator import itemgetter

def generate_regression_results_html(lod, outcome_column, indep_cols):
    regObj = LogisticRegression()
    reslist = []
    for col in indep_cols:
        ivl = {outcome_column : 'dependvar'}
        ivl['exposureVariables'] = [col]
        regrslts = regObj.doRegression(ivl, lod)
        reslist.append({'var' : col, 'ratio' : regrslts.OR[0], 'll' : regrslts.ORLCL[0], 'ul' : regrslts.ORUCL[0]})
    sortedlist = sorted(reslist, key=itemgetter('ratio'), reverse=True)
    html = '<table class="table table-striped">\n'
    # Table header
    html += '<thead>\n<tr>\n'
    for col in ['Variable','Odds Ratio','Lower Confidence Limit','Upper Confidence Limit']:
        html += f'<th style="background-color:#318CE7">{col}</th>\n'
    html += '</tr>\n</thead>\n'
    # Table body
    html += '<tbody>\n'
    for row in sortedlist:
            html += '<tr>\n'
            html += f'<th align="left" style="background-color:#318CE7">{row["var"]}</th>\n'
            html += f'<td align="center">{row["ratio"]:.4f}</td>\n'
            html += f'<td align="center">{row["ll"]:.4f}</td>\n'
            html += f'<td align="center">{row["ul"]:.4f}</td>\n'
            html += '</tr>\n'
    html += '</tbody>\n'
    html_content = f"""
        <h2>Bivariate Regression Results</h2>
        {html}
    """
    print(html_content)
```
<b>The .PGM7 for Risk Ratios</b><br>
```
READ {config:Salmonellosis.prj}:Survey_Final
PYTHON PYTHONPATH="C:\Path\to\Python\exe\python" DATASET="saldata"
>>> import sys
>>> sys.path.append("C:\\Path\\Python")
>>> from EI_bivariate_regression.EI_bivariate_logbinomial_regression import generate_regression_results_html
>>> generate_regression_results_html(saldata, 'Ill', Group_PicnicFoodsEaten)
END-PYTHON
```
<br><b>EI_bivariate_logbinomial_regression.PY</b><br><br>
This is the function that is executed with the above PGM7 code. Save this code in a file named EI_bivariate_logbinomial_regression.py and edit the PGM7 to import the generate_regression_results_html function from the file's location.
```
from epiinfo.LogBinomialRegression import *
from operator import itemgetter

def generate_regression_results_html(lod, outcome_column, indep_cols):
    regObj = LogBinomialRegression()
    reslist = []
    for col in indep_cols:
        ivl = {outcome_column : 'dependvar'}
        ivl['exposureVariables'] = [col]
        regrslts = regObj.doRegression(ivl, lod)
        reslist.append({'var' : col, 'ratio' : regrslts.RR[0], 'll' : regrslts.RRLCL[0], 'ul' : regrslts.RRUCL[0]})
    sortedlist = sorted(reslist, key=itemgetter('ratio'), reverse=True)
    html = '<table class="table table-striped">\n'
    # Table header
    html += '<thead>\n<tr>\n'
    for col in ['Variable','Risk Ratio','Lower Confidence Limit','Upper Confidence Limit']:
        html += f'<th style="background-color:#318CE7">{col}</th>\n'
    html += '</tr>\n</thead>\n'
    # Table body
    html += '<tbody>\n'
    for row in sortedlist:
            html += '<tr>\n'
            html += f'<th align="left" style="background-color:#318CE7">{row["var"]}</th>\n'
            html += f'<td align="center">{row["ratio"]:.4f}</td>\n'
            html += f'<td align="center">{row["ll"]:.4f}</td>\n'
            html += f'<td align="center">{row["ul"]:.4f}</td>\n'
            html += '</tr>\n'
    html += '</tbody>\n'
    html_content = f"""
        <h2>Bivariate Regression Results</h2>
        {html}
    """
    print(html_content)
```
