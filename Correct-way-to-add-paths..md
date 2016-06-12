BRANT depends on SPM.

Right way to add SPM paths:
1. add SPM root path;
2. run 'spm fmri'
3. savepath

Wrong way to add SPM paths:
Add with subfolders.  (Do not add all paths under SPM root path, some are internal functions called by SPM)

Right way to add BRANT path:
Add with subfolders.

If you find 'undefined xx' error, please try adding paths after removing SPM and BRANT paths.
