# Week 6 : Dashboard Crashing on `st.image(use_column_width=True)`

*Date: 13 Sep 2026*

## Error
```
TypeError: ImageMixin.image() got an unexpected keyword argument
'use_column_width'. Did you mean 'use_container_width'?
```
The error appeared in a red box on the dashboard as soon as I clicked
**Inspect Next Item**, and pointed to line 113 of `app.py`.

## Relevant Context
The failing line displays the annotated inspection image:
```python
st.image(img_rgb, use_column_width=True)
```
The app was running from the project virtual environment on Python 3.13.9
with the Streamlit version installed there (`streamlit run app.py`). The
terminal also printed many lines such as
`ModuleNotFoundError: No module named 'torchvision'`, which made it hard to
tell which message was the real problem.

## Key Observation
The `torchvision` lines were not the cause of the crash. They appeared to
come from Streamlit's file watcher trying to import optional model files
from the `transformers` package, and they repeated on every rerun. The
actual failure was the `TypeError`, which repeated once per button click.
The installed Streamlit no longer accepts `use_column_width` for
`st.image`, and the error message itself named the replacement.

## Solution
Changed the argument name on line 113:
```python
st.image(img_rgb, use_container_width=True)
```
Saved the file and clicked **Inspect Next Item** again; the annotated image
now displays. The other widgets in `app.py` (buttons and the log table)
already used `use_container_width`, so nothing else needed changing.

**Because:** Streamlit renamed this parameter in newer releases, so code
written against an older version breaks once a newer one is installed. When
a terminal is full of repeated warnings, the last line of the traceback
(the actual exception) is the one to read first.
