# Manually (most common method)

## Windows
To set up a laravel environment on Windows you will need to install php and composer.
1. [php](https://docs.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-on-iis/install-and-configure-php)
1. [composer](https://getcomposer.org/download/)

Make sure you have [cloned the repo](<https://github.com/SF-Capstone/Available-Aid/wiki/Cloning the repository>) and navigate to the top level directory.

In a terminal, run:
```
~/Available-Aid
$ php -v
```

To check that php is installed correctly. Then, run:

```
~/Available-Aid
$ composer install

~/Available-Aid
$ php artisan serve
```

## macOS

To set up a laravel environment on macOS you will need to install php and composer.
1. [php](https://www.php.net/manual/en/install.macosx.packages.php)
1. [composer](https://getcomposer.org/download/)

Make sure you have [cloned the repo](<https://github.com/SF-Capstone/Available-Aid/wiki/Cloning the repository>) and navigate to the top level directory.

In a terminal, run:
```
~/Available-Aid
$ php -v
```

To check that php is installed correctly. Then, run:

```
~/Available-Aid
$ composer install

~/Available-Aid
$ php artisan serve
```

# With `nix-shell`

This is the easiest method and will create a reproducible build environment.

Install the relevant version of `nix-shell` from [nixos.org](<https://nixos.org/download.html>)

Make sure you have [cloned the repo](<https://github.com/SF-Capstone/Available-Aid/wiki/Cloning the repository>) and navigate to the top level directory.

Create a file called `shell.nix` and populate it with the following `nix` code:
```nix
{ pkgs ? import <nixpkgs> {}
}:
pkgs.mkShell {
    name = "dev-environment";
    buildInputs = [
        pkgs.php81
        pkgs.php81Packages.composer
    ];
    shellHook = ''
        echo "Starting dev-environment..."
    '';
}
```

When you need to build the project, run `nix-shell` from the project's top level directory.

The first time you enter the shell you will need to run `composer install`

To start the server from within your nix shell, run `php artisan serve`