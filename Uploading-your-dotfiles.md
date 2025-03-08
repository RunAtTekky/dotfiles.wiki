In this section, we will discuss how to upload your dotfiles to GitHub or any other remote repository.

## Creating dotfiles
Install your desired programs and these program will create their own configuration files.

Configuration files are generally located in `~/.config/` or `~/`

Locate these files and remember the path to the file.

For example:

Path of configuration file of `i3WM` is `~/.config/i3/config`

## Creating dotfiles folder
We want to create a folder inside all config files are copied so we can upload that.

We will create a dotfiles folder in `HOME` directory

```bash
mkdir ~/dotfiles
```

## Copying config files to dotfiles folder
Now we want to copy the configuration files of programs to our `~/dotfiles/` folder.

For example path of our `i3WM` config file is `~/.config/i3/config`

### Structure of folder inside `~/dotfiles`
As `i3WM` config file has `.config` then `i3` and then `config`

`config` is the actual file

The directory containing this is `i3`

In our `~/dotfiles/` we want to have

You can give any name to the program
`~/dotfiles/<name_of_program>/.config/i3/config`

The structure should remain the same coz this is how we will be setting up the file itself in the correct place.

This command will create the structure, you may have to change the `PATH`
```bash
mkdir -p ~/dotfiles/i3/.config/i3/
```

### How to copy?
We want to copy everything inside `~/.config/i3/` to `~/dotfiles/i3/.config/i3/`

This command copies `-r: recursively (all subdirectories and all files)`
```bash
cp -r ~/.config/i3/* ~/dotfiles/i3/.config/i3/
```

Now we have `i3WM` config files in our `~/dotfiles/` folder.
