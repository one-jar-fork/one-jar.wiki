```
rsync -av rsync://one-jar.cvs.sourceforge.net/cvsroot/one-jar/\* one-jar.cvs
```

```
svn co --username=guest --password="" http://cvs2svn.tigris.org/svn/cvs2svn/trunk cvs2svn-trunk
```
This was `r5465`.
```
r5465 | mhagger | 2016-07-30 10:47:02 +0000 (Sat, 30 Jul 2016) | 16 lines

If SOURCE_DATE_EPOCH is set, use it for manpages

To improve build reproducibility, use the value of the environment
variable SOURCE_DATE_EPOCH as the date to embed in manpages if it is
set, rather than unconditionally using the current date. The idea is
that packaging systems can feed in the date of the last source
modification, so that the result is the same no matter when the package
is built. See the SOURCE_DATE_EPOCH specification [1] for more
information.

This was reported as Debian bug #831066 [2].

[1] https://reproducible-builds.org/specs/source-date-epoch/
[2] https://bugs.debian.org/831066

Suggested-by: Chris Lamb <lamby@debian.org>
```

```
cp cvs2svn-trunk/cvs2git-example.options cvs2git.options
```

```
vi cvs2git.options
```
See the contents below.

```
cvs2svn-trunk/cvs2git --options=cvs2git.options
```

```
mkdir one-jar.git
cd one-jar.git
git init --bare
git fast-import --export-marks=../cvs2git-tmp/git-marks.dat < ../cvs2git-tmp/git-blob.dat
git fast-import --import-marks=../cvs2git-tmp/git-marks.dat < ../cvs2git-tmp/git-dump.dat
```

```
git clone one-jar.git one-jar
```

```
cd one-jar/
git remote remove origin
git remote add origin git@github.com:one-jar-fork/one-jar.git
git config --global push.default matching
git push -u --tags origin master
git checkout branch_0_9_7
git push -u --tags origin branch_0_9_7
```
