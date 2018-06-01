- On very few occasions, top level build scripts fail to build one of the external libraries randomly.
When the details are analyzed it is seen that compilation fails due to not-existing cpu specific instructions.
When the top level script is run again the error disappears. I guess somehow cleaning the previous architecture build fails and this breaks the new compilation for that library. It wasn't possible to find the exact cause of this issue since it happens rarely and disappears on the next run.

- When installed build tools' versions conflict with library configuration scripts, build process fails with the following error message. It does not happen frequently but when it does, `autoreconf` should be called for failed external library. You can manually call it in library's source folder under `src` or set `--reconf-LIBRARY` option which does it for you automatically.
```
  configure.ac:7: error: version mismatch.  This is Automake 1.15.1,
  configure.ac:7: but the definition used by this AM_INIT_AUTOMAKE
  configure.ac:7: comes from Automake 1.15.  You should recreate
  configure.ac:7: aclocal.m4 with aclocal and run automake again.
  WARNING: 'automake-1.15' is probably too old.
           You should only need it if you modified 'Makefile.am' or
           'configure.ac' or m4 files included by 'configure.ac'.
           The 'automake' program is part of the GNU Automake package:
           <http://www.gnu.org/software/automake>
           It also requires GNU Autoconf, GNU m4 and Perl in order to run:
           <http://www.gnu.org/software/autoconf>
           <http://www.gnu.org/software/m4/>
           <http://www.perl.org/>
```