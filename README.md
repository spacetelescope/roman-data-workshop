# Nancy Grace Roman Telescope Data Workshop

> [!NOTE]
> If you have any problems with any of these steps, please check if your problem has
> already been reported as [an issue](https://github.com/spacetelescope/roman-data-workshop/issues/).
> If not, please [create a new issue](https://github.com/spacetelescope/roman-data-workshop/issues/new?assignees=&labels=workshop-question&template=question-from-workshop-participant.md&title=%5BQuestion%5D+Summarize+your+question+here).

## 1. Install `conda`, if not already installed

A Conda distribution provides the `conda` command, which lets you create, manage, and switch to (`activate`) environments.
This means you can have multiple installations of Python on your computer, including packages installed at specific versions, and easily switch between them.

> [!NOTE]
> **FOR WINDOWS USERS ONLY**
> If you are using Windows, we now recommend using the Windows Subsystem for Linux (WSL) instead of native Windows tools.
> WSL is an optional Windows feature that results in fewer install headaches and lets you seamlessly use Linux software on Windows.
>
> To install WSL on your machine, follow [Microsoft’s installation instructions](https://docs.microsoft.com/en-us/windows/wsl/install):
>
> ```shell
> wsl --install
> ```
>
> You'll probably also want [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/install)
> for a terminal experience similar to macOS or Linux.

In a terminal window, check if you already have `conda` installed:

```shell
conda info
```

If you already have `conda` installed, skip to the next step.

Otherwise, [install Miniforge](https://conda-forge.org/download/) to get `conda`:

https://conda-forge.org/download/

> [!TIP]
> Miniforge comes preconfigured to use the `conda-forge` channel and also includes `mamba`,
> a drop-in replacement for `conda` with much faster performance.
> To use `mamba`, simply replace `conda` with `mamba` in the commands shown here.

## 2. Initialize `conda`, if not already initialized

Run `conda init` to be able to `activate` and `deactivate` environments (you only need to do this once after installing `conda`):

```shell
conda init $SHELL
```

## 3. Install `git`, if not already installed

At the prompt, check whether Git is already installed:

```shell
git --version
```

If the output shows a Git version, skip to the next step. Otherwise, install Git:

```shell
conda install git
```

## 4. Clone this repository from GitHub

Run the following command to retrieve this repository from GitHub:

```shell
git clone https://github.com/spacetelescope/roman-data-workshop.git
```

> [!TIP]
> Alternatively, you may download this repository as a ZIP file from the following URL:
> https://github.com/spacetelescope/roman-data-workshop/archive/refs/heads/main.zip

## 5. Create a new `conda` environment for the workshop

In a terminal, navigate to the new `roman-data-workshop` directory:

```shell
cd roman-data-workshop
```

> [!WARNING]
> If you already have an old `roman-data-workshop-env` environment, we recommend you delete it now and create a fresh environment:
>
> ```shell
> conda env remove -n roman-data-workshop-env
> ```
>
> Alternatively you may try updating the packages in your old environment by following the instructions in [`UPDATING.md`](./UPDATING.md)

Create a new Conda environment from the definition file, then switch to it with `conda activate`

```shell
conda env create --file 00_install/environment.yml
conda activate roman-data-workshop-env
```

Your terminal prompt should now show the name of the activated environment (something like the following):
```shell
(roman-data-workshop-env)>
```

## 6. Download Workshop Data

Run the following to download the data files used by these notebooks:

```shell
python data/download.py
```

## 7. Start Jupyter Notebook Server on your computer to run notebooks in your web browser

Start the Jupyter server on your local computer, with which you can view the Jupyter notebooks
(this must be done from within the `roman-data-workshop` directory):

```shell
jupyter notebook
```

Your browser will open a new page / tab at `localhost`, showing a listing of the current
directory (including subdirectories).

Click into one of the notebook directories, double-click on a notebook, and wait for it to launch.
In the top right corner, if you see a blue `Kernel Ready` message appear, then all is well.

> [!NOTE]
> If you see a red `Kernel Error` in the top right corner, click on it and scroll down to see the error message.
> If it says `FileNotFoundError`, shut down the notebook server from your terminal (`Ctrl-C`) and then run this command:
>
> ```shell
> python -m ipykernel install --user
> ```
>
> Then, try running `jupyter notebook` again as above, and the `Kernel Error` should be fixed.
> You can try running the first cell (usually an `import`) to check.

## Additional Resources

- [Set up git](https://help.github.com/articles/set-up-git/)
- [Conda Users Guide](https://docs.conda.io/projects/conda/en/latest/user-guide/)
- [Instructions for keeping this repo up to date](UPDATING.md)
