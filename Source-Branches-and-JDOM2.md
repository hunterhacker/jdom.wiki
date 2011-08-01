The migration from CVS to GitHub was done using a single 'master' branch. This branch represented the most current state of the CVS as at the end of the JDOM 1.1.1 code cycle.

The 'standard' development model for JDOM in GitHub will be to keep development on the master branch, and then create a version branch when needed.

Currently branches exist for JDOM 1.0, JDOM 1.1, and JDOM 1.1.1

If need be, these branches can be used for future releases on the pre-JDOM2.0 code. (perhaps a 1.1.2 release, or something). Also, they can be used to easily inspect the code state at those points in time.

The JDOM 1.1.1 branch was easy to create, but relies on it being the very first action after migrating from CVS:

    git checkout -b jdom-1.1.1
    git push origin jdom-1.1.1

for previous versions (1.1 and 1.0) the full history of JDOM was inspected and the build notes/dates of the releases correlated to the JDOM history. Then, it became:

    git checkout -b jdom-1.1 d87a05437ce136214f9334c8312453593f7db8c3
    git push origin jdom-1.1

and

    git checkout -b jdom-1.0 7c3b7a90529c404121363ed47a1548274fcbc648
    git push origin jdom-1.0

The JDOM2 development will be done on the master branch now.