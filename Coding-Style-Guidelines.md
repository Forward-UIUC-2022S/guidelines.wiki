Each coding language has its own naming conventions (for classes, variables, functions, etc.). Many of you are using Python, so I have included those naming conventions below. Some of you will be using other languages as well, so make sure you know the conventions for your language as they will be different! 


## Python 

Many of your modules rely heavily on Python. The full official style guide can be found on this link: 
https://www.python.org/dev/peps/pep-0008/

I have highlighted some of the basics below:
Variables are named using snake_case
Example:	`num_papers, word_to_idx` 

Functions are also named using 	`snake_case(args)`
Module level constants use	`CAPS_WITH_SPACES = 2`
Python classes follow		`class MyClassCapsWords:`  

Try to use full sentences while commenting, capitalize the first letter. Indent comment to the same level as the code being referred to. There are two types of comments:

Multiline comments (A.K.A. docstrings): used to document all important, modular components in python (i.e. modules, functions, classes, and methods). Example: 

```python
def complex(real=0.0, imag=0.0):
    """Form a complex number.

    Keyword arguments:
    real -- the real part (default 0.0)
    imag -- the imaginary part (default 0.0)
    """
    if imag == 0.0 and real == 0.0:
        return complex_zero
    ... 
```

Single line comments: used to document snippets of codes within modular components. Example: 

```python
# Convert and store paper information
papers = []
for entity in entities:
    paper = _create_paper_json(entity)

    if paper is not None:
        papers.append(paper)

return papers
```

	
Use descriptive names for function and variables. 


A few additional miscellaneous tips for Python coding:

To test if a variable equals None, use 

```python
if author_id is None:
    pass
```


When transforming each element of an array, considering using the following shorthand notation:

```python
author_names = [t[0] for t in author_tuples]
```

For simple transformations, this syntax easier to use and improves readability when compared to for loops. However, for more complex transformations, you should stick to for loops.








## SQL Statements

Many of your modules may need to interact with a database, which means you will likely have to embed sql statements in your code. Make sure to use indentation and line breaks to make your SQL readable within your module. 

Examples of bad SQL statement formatting: 

```
test_sql = “SELECT publication_id, parent_id, MAX(npmi * citation) AS publ_kw_score
FROM Publication_Author JOIN Publication_FoS ON publication_id = publication_mag_id
JOIN Publication ON Publication.id = publication_id JOIN Top_Keywords ON FoS_id = Top_Keywords.id WHERE author_id = %s
GROUP BY publication_id, parent_id”
 
cur.execute(test_sql)
```


In the above Python code snippet, the various clauses of the SQL statements are jumbled and hard to distinguish. Indentation and line breaks are not used. Below are examples of good SQL formatting: 

```
test_sql = “””
    SELECT publication_id, parent_id, 
    MAX(npmi * citation) AS publ_kw_score

    FROM Publication_Author 
    JOIN Publication_FoS ON publication_id = publication_mag_id
    JOIN Publication ON Publication.id = publication_id 
    JOIN Top_Keywords ON FoS_id = Top_Keywords.id 

    WHERE author_id = %s
    GROUP BY publication_id, parent_id 
“””
 
cur.execute(test_sql)
```


Another different, but still well-formatted SQL statement: 

```
test_sql = “””
    SELECT 
        publication_id, parent_id, MAX(npmi * citation) AS publ_kw_score

    FROM 
        Publication_Author 
    JOIN 
        Publication_FoS ON publication_id = publication_mag_id
    JOIN 
        Publication ON Publication.id = publication_id 
    JOIN 
        Top_Keywords ON FoS_id = Top_Keywords.id 

    WHERE 
        author_id = %s
    GROUP BY 
        publication_id, parent_id 
“””
 
cur.execute(test_sql)
```


Everyone’s coding style will be slightly different, but whatever format you use for writing your SQL statements, make sure it is very readable and structured. 


## Github

Command of Github is an essential skill to maintain code. Use commits to save your work at appropriate intervals with descriptive commit messages. Try to keep commit messages short (relative to code comments). 

Use `.gitignore` for large datafiles, and package files. Use git branches when working on a feature that might take a while to implement and whose development would interfere with your module’s current functionality. 

Avoid using multiple copies of the same file for versioning, use Github for versioning instead. 




## Project Structure

Employ folders with descriptive names and proper grouping of files to allow other users to easily find and navigate your code. For example, put all the data files under one folder. The structure of everyone’s module will vary. Here is a basic recommended project template

```
firstname-lastname-repo-name/
    - requirements.txt
    - data/ 
        -- eval_articles.csv
        -- train_articles.csv
        -- Keywords_Springer.csv
    - models/
        -- large-train-ml-model/
    - src/
        -- all_main_python_files.py
    - tests/
       -- test1.py
```

Maintain a requirements.txt file for all python modules (for dependencies installation). You can always test whether your requirements.txt has covered everything by creating a new Python virtual environment, activating it, then running pip install -r requirements.txt, and finally, trying running your module in this virtual environment. If your module runs without error, you have likely included all dependencies. 

As always, maintain code modularity on all granularities (function, file, folder)


## Test Cases 

Each module will have various testable components. It is a good idea to make sure the flow of your module works (from input to output) for dummy data and all edge cases are being handled properly. 

Modularly organized code will easily induce tests for corresponding parts of your code. Any new logic 

Try to test any and all branching of your code (i.e. conditions on if statements / code coverage) to avoid surprises later when your module is being used. 

