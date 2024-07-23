## Create a sequence plugin within sugar

First, have a look at other plugins in the `sugar/_io` folder.

1. Fork the repository to your account and create a new branch
2. Create a new module or package inside the `sugar/_io` folder, e.g. `myseq.py`.
3. Use the following template to provide reading and/or writing functionality for your format:
```
"""
My Fancy Seq Plugin

This is an example sequence file format. The layout is the following:
#MyFancySeqFormat
seq1 AAATTGGGCCC
seq2 ATGGCT
"""

# To add read support you have to either define an iter_ or read function or both.
# To add write support you have to either define an append or write function or both.


from sugar import BioBasket, BioSeq
from sugar._io.util import _add_fmt_doc

# Use the following flag to indicate, that your file format is not text-based,
# but binary-based, the passed file handlers will have been opened in binary mode.
#binary_fmt = True

# optional, filename extensions for automatic discovery of file format
# when writing
filename_extensions = ['mfseq']

def is_format(f, **kw):
    """
    Function is optional, used for auto-discovery of format when reading

    It should return True if the format is detected,
    otherwise it may raise any exception or return False.
    """
    content = f.read(50)
    return content.strip().lower().startswith('#myfancyseqformat')

# The function decorators are used to automatically append a warning
# to the docstring, that this function should be called via the main
# iter_ or read functions.
@_add_fmt_doc('read')
def iter_(f, optional_argument=None):
    """
    The iter_ function expects a file handler and has to yield BioSeq opjects.

    You can define optional arguments.
    """
    for line in f:
        if line.strip() != '' and not line.startswith('#'):
            seqid, data = line.split()
            yield BioSeq(data, id=seqid)

@_add_fmt_doc('read')
def read(f, **kw):
    """
    The read function expects a file handler and has to return a BioBasket object
    """
    # We are lazy here and reuse iter_
    return BioBasket(list(iter_(f, **kw)))

@_add_fmt_doc('write')
def append(seq, f, **kw):
    """
    Write a single seq to file handler
    """
    f.write(f'{seq.id} {seq.data}\n')

@_add_fmt_doc('write')
def write(seqs, f, **kw):
    """
    Write a BioBasket object to file handler
    """
    f.write('#MyFancySeqFormat 3.14159\n')
    for seq in seqs:
        # be lazy again
        append(seq, f, **kw)
```
4. Add your plugin to the `FMTS` list in `sugar/_io/util.py`
5. Register the plugin in the `pyproject.toml` file:
```
[project.entry-points."sugar.io"]
myfancyseqfmt = "sugar._io.myfancyseqfmt"
```
6. Write some tests in a new file `sugar/tests/test_io_myfancyseqplugin.py`.
7. Re-Install your branch of sugar and check that everything is working, also run the tests
```
from sugar import read
seqs = read('example.mfseq')
print(seqs)
```
8. Crete a pull request to get your plugin into the main repository.

## Create a sequence plugin which can be used within sugar, but is located in an external package

Create your own package by following only steps 3 and 5 above. When your package is installed you can still read seq files with the commands given in point 7.

## Create a features plugin within sugar or in an external package

This is analogous to the sequence plugin. It can even be located in the same file as the sequence plugin. 

Use the following variables and function definitions instead:

```
from sugar.core.fts import FeatureList, Location, Feature
from sugar._io.util import _add_fmt_doc

#binary_fmt_fts
filename_extensions_fts
def is_format_fts(f, **kw)

@_add_fmt_doc('read_fts')
def read_fts(f, **kw)
    ...
    return FeatureList(fts)

@_add_fmt_doc('write_fts')
def write_fts(fts, f, **kw):
    f.write(...)
```



