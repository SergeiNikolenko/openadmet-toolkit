API Documentation
=================

Database
--------

Tools for querying and curating data from public databases such as ChEMBL.

.. autosummary::
   :toctree: autosummary

   openadmet.toolkit.database.chembl
   openadmet.toolkit.database.chembl_experimental
   openadmet.toolkit.database.pdb
   openadmet.toolkit.database.process_utils
   openadmet.toolkit.database.rcsb_utils

Cheminformatics
---------------

Molecular standardization, fingerprinting, and cheminformatics utilities
built on RDKit.

.. autosummary::
   :toctree: autosummary

   openadmet.toolkit.chemoinformatics.rdkit_funcs
   openadmet.toolkit.chemoinformatics.activity_funcs
   openadmet.toolkit.chemoinformatics.data_curation
   openadmet.toolkit.chemoinformatics.filters
   openadmet.toolkit.chemoinformatics.retrosynth

Filtering
---------

Physicochemical property filters for compound libraries (e.g. Lipinski,
lead-likeness).

.. autosummary::
   :toctree: autosummary

   openadmet.toolkit.filtering.filter_base
   openadmet.toolkit.filtering.physchem_filters

Cofolding
---------

Interfaces for protein–ligand cofolding tools (Boltz, Chai-1).

.. autosummary::
   :toctree: autosummary

   openadmet.toolkit.cofolding.cofold_base
   openadmet.toolkit.cofolding.boltz
   openadmet.toolkit.cofolding.chai1
