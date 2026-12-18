.. _setup:

Setting up your system
======================

On `Binder <https://mybinder.org/v2/gh/MRChemSoft/vampyr-coven/main?urlpath=lab%2Ftree%2Fcontent%2Fnotebooks>`_ the notebooks run without any setup.

To run them on your own machine, install `Miniconda <https://docs.conda.io/en/latest/miniconda.html>`_ and then

.. code-block:: bash

   git clone https://github.com/MRChemSoft/vampyr-coven.git
   cd vampyr-coven
   conda env create -f environment.yml
   conda activate vampyr-coven
   ./postBuild
   jupyter lab content/notebooks

``postBuild`` builds VAMPyR from source, because the notebooks need a newer version than the one on conda-forge.
