# Getting Everything Up To Date

If you downloaded and installed your directory and conda environment before the workshop, good for you!  We appreciate
it. However, there may well have been some updates made to the materials we are going to use in the workshop, so...

## 1. Updating your files

Open a terminal and navigate to the `roman-data-workshop`, and then run `git pull` to update your local files:

```shell
cd roman-data-workshop
git pull
```

If there are errors when attempting to update, reset your local files to match the remote
(this *will destroy* any local file changes you have made):

```shell
git reset --hard origin/main
```

> [!TIP]
> If you did NOT use `git` to download this repository, delete your existing directory and re-download the ZIP file:
> https://github.com/spacetelescope/roman-data-workshop/archive/refs/heads/main.zip

## 2. Double-check your Conda environment

Assuming you properly installed your `roman-data-workshop-env` conda environment, you should be able to:

a. activate that conda environment, and
b. go to the original installation directory, and then
c. check to see if your environment still meets the requirements.

Let's do that now. Start by activating the `conda` environment:

```shell
conda activate roman-data-workshop-env
```

Then move to the `roman-data-workshop` directory if not already there:

```shell
cd roman-data-workshop
```

Next, check if the environment is still up-to-date:

```shell
python 00_install/verify_install.py
```

If this check reports no issues, you are done. Otherwise, continue below.

## 3. Verify installed packages are up to date

If the `verify_install.py` script reports that some package (for example `numpy`) has incorrect versions,
run `conda list <package>` and check the output:

```shell
conda list numpy
```

The output will look something like the following:

```
# Name                    Version                   Build  Channel
numpy                     1.22.4                   pypi_0    pypi
```

or like this:

```
# Name                    Version                   Build  Channel
numpy                     1.22.3          py310hdcd3fac_0
numpy-base                1.22.3          py310hfd2de13_0
```

If the package was installed with `pip`, the `Build` and `Channel` columns will include `pypi`,
and you can upgrade it with `pip install --upgrade <package>`:

```shell
pip install --upgrade numpy
```

Otherwise, update it with `conda update <package>`:

```shell
conda update numpy
```

Once you have performed the updates, check your installation again using `verify_install.py`:

```shell
python 00_install/verify_install.py
```

You should now be up-to-date.
