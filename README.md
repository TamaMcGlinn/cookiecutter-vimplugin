# cookiecutter-vimplugin

Powered by [Cookiecutter](https://github.com/audreyr/cookiecutter), this template is for creating vimscript plugins compatible with Vim 8/9 and NeoVim.

## Features

- readme
- ftplugin
- namespaced function
- vim help file
- (just delete the files you don't need)

## Usage

Let's pretend you want to create a vimplugin called "echo". Rather than starting from scratch maybe copying 
some files and then editing the results to include your name, email etc, just get cookiecutter to do all the work.

First, get Cookiecutter:
```console
$ pip install cookiecutter
```

Alternatively, you can install `cookiecutter` with homebrew:
```console
$ brew install cookiecutter
```

Finally, run it in your plugin dir (example is for [Plug](https://github.com/junegunn/vim-plug)):
```console
$ cd ~/.vim/plugged
$ cookiecutter gh:{{cookiecutter.github_username}}/cookiecutter-vimplugin
```

Answer the prompts:
```console
  [1/3] app_name (myvimplugin): echo     
  [2/3] github_username (TamaMcGlinn): YourName
  [3/3] full_name (Tama McGlinn): Your Name
```

Enter the project and take a look around:
```console
$ cd vim-echo/
$ ls
README.md  autoload  doc  ftplugin  plugin
$ vim README.md
```

Edit the README.md and doc/echo.txt, maybe delete the ftplugin if your plugin doesn't have its own filetype, etc.

## Setting your defaults

To avoid typing things that you will choose the same, you can
put them in the yaml file `~/.cookiecutterrc` like so:

```yaml
default_context:
    full_name: "Your name here"
    email: "your email here"
    github_username: "{{cookiecutter.github_username}}"
```

And then these will be your defaults in all cookiecutter templates.
