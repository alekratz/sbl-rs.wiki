# Getting started
Getting started with SBL is relatively simple.

1. Clone the repository. It's not on PIP yet - but it will soon enough.
    * `git clone https://github.com/alekratz/sbl.git`
2. Optionally, create a virtualenv.
    * Install `virtualenv` via `pip` if you haven't already.
        * `pip install virtualenv`
    * `virtualenv -p python3.6 venv`
    * `source venv/bin/activate`
3. Install SBL.
    * `./setup.py install`
    * Optionally, if you want to hack on SBL, using the `develop` command for
      `./setup.py` will create symlinks instead of copying sources, so your
      changes propagate to the installed binaries.
4. Run the test program.
    * `sbl test.sbl`

For more examples, check the `test.sbl` file in the root directory, and check
out both the [[language details|Language-details]] and
[[builtin functions|Builtin-functions]] wiki pages.

## Gotchas
Unfortunately, running `sbl/sbl.py` from the command line directly doesn't
work. This is a planned feature, but not very high priority because of
virtualenv.
