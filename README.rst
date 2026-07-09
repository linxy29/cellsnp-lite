============
Cellsnp-lite
============

|conda| |platforms| |license|

.. |conda| image:: https://anaconda.org/bioconda/cellsnp-lite/badges/version.svg
    :target: https://bioconda.github.io/recipes/cellsnp-lite/README.html
.. |platforms| image:: https://anaconda.org/bioconda/cellsnp-lite/badges/platforms.svg
   :target: https://bioconda.github.io/recipes/cellsnp-lite/README.html
.. |license| image:: https://anaconda.org/bioconda/cellsnp-lite/badges/license.svg
   :target: https://bioconda.github.io/recipes/cellsnp-lite/README.html



About this fork — transcriptome support & loose read filtering
--------------------------------------------------------------
**This is a modified fork of cellsnp-lite.** The changes live on the
``transcriptome-loose-filtering`` branch and let cellsnp-lite process BAM files
aligned to a **transcriptome** reference (thousands of transcript/gene contigs
instead of chromosomes ``1..22``) and **loosen read filtering** so that
essentially every covered position is reported. Together these reproduce the
behaviour of the original Python *cellSNP* tool on SHAPE-MAP / rRNA data.

Only two options are added; all other behaviour is identical to upstream
cellsnp-lite. Full details, build notes and a validation report are in
``MODIFICATIONS_transcriptome_looseFilter.md``.

What is different from upstream cellsnp-lite
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#. ``--chrom ALL_IN_BAM`` **(new value; alias** ``ALL`` **)** — read *all*
   reference names from the input BAM/SAM/CRAM header and pile up every one of
   them. Upstream ``--chrom`` only accepts an explicit comma-separated list
   (default ``1..22``), which is impractical for a transcriptome with thousands
   of references.

#. ``--maxFLAG INT`` **(re-enabled)** — skip reads whose FLAG value is greater
   than ``INT`` (the same semantics as Python cellSNP). When ``--maxFLAG`` is
   given and ``--exclFLAG`` is not, the default FLAG *bitmask* filter — which
   drops SECONDARY / QCFAIL / duplicate reads — is turned off, so those reads are
   kept. Negative (the default) disables the option.

The existing ``--minMAPQ`` and ``--minLEN`` options already fully disable the
MAPQ and mapped-length filters when set to ``0`` in upstream cellsnp-lite, so no
change was needed for those. Note that with ``--maxFLAG`` this fork counts a few
edge / ``N``-base reads that Python cellSNP drops, so its reported depth is
slightly higher (never lower) — looser by design; see the modifications document
for specifics.

How to use the transcriptome + loose-filtering version
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Build from this fork.** The only real dependency is htslib. The easiest way to
get it — plus a C compiler — is a conda environment; then the htslib "prefix" is
simply that environment's ``$CONDA_PREFIX`` (it contains ``include/htslib/`` and
``lib/libhts.so``), so you never have to hunt for paths.

.. code-block:: bash

  # 1. an environment that provides htslib (+ a C compiler and make)
  conda create -n cellsnp-build -c bioconda -c conda-forge htslib c-compiler make -y
  conda activate cellsnp-build

  # 2. build — HTS is just the active env; use the shared lib so linking is clean
  git clone https://github.com/linxy29/cellsnp-lite.git
  cd cellsnp-lite
  ./configure --with-htslib=system \
      CPPFLAGS="-I$CONDA_PREFIX/include" \
      LDFLAGS="-L$CONDA_PREFIX/lib -Wl,-rpath,$CONDA_PREFIX/lib"
  make -j4

  # 3. (optional) put it on your PATH
  cp cellsnp-lite "$CONDA_PREFIX/bin/"

The build bakes an rpath to that env's htslib, so ``cellsnp-lite`` runs directly
whenever the environment is active — no ``LD_LIBRARY_PATH`` needed. If you already
have an environment with htslib (e.g. the one you run *cellSNP* or *samtools*
from), just ``conda activate`` it and skip step 1.

If ``make`` complains that it is trying to re-run automake (e.g. ``aclocal-1.13``
missing), run this once and then ``make`` again:

.. code-block:: bash

  touch aclocal.m4 configure Makefile.in conf.h.in conf.h config.status Makefile

**Run** on a transcriptome-aligned, coordinate-sorted, indexed BAM (index it with
``samtools index`` first). This is the whole-transcriptome, loose-filtering
equivalent of the Python cellSNP command:

.. code-block:: bash

  ./cellsnp-lite \
      -s sample.bam -b barcodes.tsv -O out_dir -p 8 \
      --chrom ALL_IN_BAM --cellTAG CB --UMItag None \
      --minCOUNT 1 --minLEN 0 --minMAPQ 0 --maxFLAG 4096

Outputs are the usual cellsnp-lite files in ``out_dir``: ``cellSNP.base.vcf``,
``cellSNP.samples.tsv`` and the ``cellSNP.tag.{AD,DP,OTH}.mtx`` matrices.

**Tip:** a whole transcriptome (tens of thousands of contigs) is I/O-bound in the
merge step. If you only need specific references, list them instead of
``ALL_IN_BAM`` and the run finishes in seconds, e.g. ``--chrom 18S,MT-RNR1,MT-RNR2``.


Cellsnp-lite: Efficient Genotyping Bi-Allelic SNPs on Single Cells
------------------------------------------------------------------
Cellsnp-lite is a C/C++ tool for efficient genotyping bi-allelic SNPs on
single cells.
You can use *cellsnp-lite* after read alignment to obtain the
*snp x cell* pileup UMI or read count matrices for each alleles of given or
detected SNPs.

The output from *cellsnp-lite* can be directly used for downstream analysis
such as:

#. Donor deconvolution in multiplexed single-cell RNA-seq data 
   (e.g., with vireo_). 
#. Allele-specific CNV analysis in single-cell or spatial transcriptomics data
   (e.g., with Numbat_, XClone_, or CalicoST_).
#. Clonal substructure discovery using single cell mitochondrial variants 
   (e.g., with MQuad_).

Cellsnp-lite has following features:

* **Wide applicability:** *cellsnp-lite* can take data from various omics as 
  input, including RNA-seq, DNA-seq, ATAC-seq, either in bulk or single cells.
* **Simplified user interface** that supports parallel computing, cell barcode
  and UMI tags.
* **High efficiency** in terms of running speed and memory usage, with highly
  concordant results compared to existing methods.

For details of the tool, please checkout our paper:

    Xianjie Huang, Yuanhua Huang, Cellsnp-lite: an efficient tool for 
    genotyping single cells, 
    Bioinformatics, Volume 37, Issue 23, December 2021, Pages 4569–4571, 
    https://doi.org/10.1093/bioinformatics/btab358


Installation
------------
Cellsnp-lite depends on several external libraries such as htslib_. 
We highly recommend installing cellsnp-lite via conda_ to avoid potential 
issues regarding dependency.

.. code-block:: bash

  conda install -c bioconda cellsnp-lite
  

Alternatively, you may also compile from source code. For details, please 
check `install from this github repo`_ in the user guide.


Manual
------
The full manual is available in the user guide at 
https://cellsnp-lite.readthedocs.io


FAQ and feedback
----------------
For troubleshooting, please have a look of `FAQ.rst`_, and we welcome reporting 
any issue_ for bugs, questions and new feature requests.


Acknowledgement
---------------
Cellsnp-lite heavily depends on htslib_ for accessing high-throughput 
sequencing data. 
In addition, it uses the ``kvec.h`` file (from klib_) for dynamic array
usage and the ``thpool.{h,c}`` files (from C-Thread-Pool_) for
thread pool management.


.. _C-Thread-Pool: https://github.com/Pithikos/C-Thread-Pool
.. _CalicoST: https://github.com/raphael-group/CalicoST
.. _conda: https://docs.conda.io/en/latest/
.. _FAQ.rst: https://github.com/single-cell-genetics/cellsnp-lite/blob/master/docs/main/FAQ.rst
.. _htslib: https://github.com/samtools/htslib
.. _install from this github repo: https://cellsnp-lite.readthedocs.io/en/latest/main/install.html#install-from-this-github-repo-latest-stable-dev-version
.. _issue: https://github.com/single-cell-genetics/cellsnp-lite/issues
.. _klib: https://github.com/attractivechaos/klib
.. _MQuad: https://github.com/single-cell-genetics/MQuad
.. _Numbat: https://github.com/kharchenkolab/numbat
.. _vireo: https://github.com/huangyh09/vireo
.. _XClone: https://github.com/single-cell-genetics/XClone

