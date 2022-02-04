relative links:
* https://www.ncbi.nlm.nih.gov/Structure/mmdb/mmdbsrv.cgi?dps=0&uid=1ADG
* https://www.ncbi.nlm.nih.gov/Structure/icn3d/full.html?&mmdbid=55146&bu=1&showanno=1&source=full-feature
* https://pypi.org/project/atomium/
* https://www.ncbi.nlm.nih.gov/Structure/MMDB/mmdb.shtml
* https://atomium.bio/overview.html#models-and-assembly
* https://www.uniprot.org/uniprot/P00327
* https://github.com/samirelanduk/ZincBindPredict/blob/18398ccc45857e6a83f8a176cf6eddf5f4fc455d/data/common.py#L37

steps to recreate state:

```
(torch) kyle@yuki-chan zincbind2$ python
Python 3.8.5 (default, Sep  4 2020, 07:30:14) 
[GCC 7.3.0] :: Anaconda, Inc. on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
>>> 
>>> 
>>> 
>>> import atomiun
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ModuleNotFoundError: No module named 'atomiun'
>>> import atomium
>>> pdb = atomium.fetch("1ADG")
>>> pdb
<1ADG.cif File>
>>> 
>>> 
>>> 
>>> 
>>> 
>>> 
>>> pdb.model
<Model (1 chain, 3 ligands)>
>>> pdb.model.chain("A")
<Chain A (374 residues)>
>>> pdb.model.chain("D")
>>> 
>>> pdb.title
'CRYSTALLOGRAPHIC STUDIES OF TWO ALCOHOL DEHYDROGENASE-BOUND ANALOGS OF THIAZOLE-4-CARBOXAMIDE ADENINE DINUCLEOTIDE (TAD), THE ACTIVE ANABOLITE OF THE ANTITUMOR AGENT TIAZOFURIN'
>>> pdb.inspect
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'File' object has no attribute 'inspect'
>>> 
>>> pdb2.open(~/downloads/1adg.pdb)
  File "<stdin>", line 1
    pdb2.open(~/downloads/1adg.pdb)
               ^
SyntaxError: invalid syntax
>>> pdb2.open("~/downloads/1adg.pdb")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'pdb2' is not defined
>>> pdb2 = atomium.open("~/downloads/1adg.pdb")
Traceback (most recent call last):
  File "/home/kyle/.miniconda3/envs/torch/lib/python3.8/site-packages/atomium/utilities.py", line 38, in open
    with builtins.open(path) as f: filestring = f.read()
FileNotFoundError: [Errno 2] No such file or directory: '~/downloads/1adg.pdb'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/kyle/.miniconda3/envs/torch/lib/python3.8/site-packages/atomium/utilities.py", line 40, in open
    with builtins.open(path, "rb") as f: filestring = f.read()
FileNotFoundError: [Errno 2] No such file or directory: '~/downloads/1adg.pdb'
>>> pdb2 = atomium.open("~/Downloads/1adg.pdb")
Traceback (most recent call last):
  File "/home/kyle/.miniconda3/envs/torch/lib/python3.8/site-packages/atomium/utilities.py", line 38, in open
    with builtins.open(path) as f: filestring = f.read()
FileNotFoundError: [Errno 2] No such file or directory: '~/Downloads/1adg.pdb'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/kyle/.miniconda3/envs/torch/lib/python3.8/site-packages/atomium/utilities.py", line 40, in open
    with builtins.open(path, "rb") as f: filestring = f.read()
FileNotFoundError: [Errno 2] No such file or directory: '~/Downloads/1adg.pdb'
>>> pdb2 = atomium.open("/home/kyle/Downloads/1adg.pdb")
>>> pbd2.title
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'pbd2' is not defined
>>> pdb2.title
'CRYSTALLOGRAPHIC STUDIES OF TWO ALCOHOL DEHYDROGENASE-BOUND ANALOGS OF THIAZOLE-4-CARBOXAMIDE ADENINE DINUCLEOTIDE (TAD), THE ACTIVE ANABOLITE OF THE ANTITUMOR AGENT TIAZOFURIN'
>>> 
>>> 
>>> 
>>> pdb2.mmtf.get_atoms_list
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'File' object has no attribute 'mmtf'
>>> pdb2.chains
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'File' object has no attribute 'chains'
>>> pdb1.chains
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'pdb1' is not defined
>>> pdb.chains
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'File' object has no attribute 'chains'
>>> pdb
<1ADG.cif File>
>>> pdb.model.chains
<bound method query.<locals>.structures of <Model (1 chain, 3 ligands)>>
>>> pdb.mmtf.get_atoms_list
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'File' object has no attribute 'mmtf'
>>> pdb.model.ligands()
{<Ligand ZN (A.376)>, <Ligand ZN (A.377)>, <Ligand SAD (A.378)>}
>>> pdb.model.ligand(id="A.376")
<Ligand ZN (A.376)>
>>> pdb.model.ligand(id="A.376").nearby_atoms
<bound method AtomStructure.nearby_atoms of <Ligand ZN (A.376)>>
>>> a = pdb.model.ligand(id="A.376").nearby_atoms
>>> a
<bound method AtomStructure.nearby_atoms of <Ligand ZN (A.376)>>
>>> type(a)
<class 'method'>
>>> a
<bound method AtomStructure.nearby_atoms of <Ligand ZN (A.376)>>
>>> zn1 = pdb.model.ligand(id="A.376")
>>> zn1
<Ligand ZN (A.376)>
>>> nz1.nearby_residues
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'nz1' is not defined
>>> zn1.nearby_residues
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Ligand' object has no attribute 'nearby_residues'
>>> zn1.nearby_residues()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Ligand' object has no attribute 'nearby_residues'
>>> zn1.nearby_residues(2.8)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
AttributeError: 'Ligand' object has no attribute 'nearby_residues'
>>> zn1.mass
65.39
```