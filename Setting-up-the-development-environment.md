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

### Credentials
To be able to build and run the project you will need to add a few untracked files from the Shared Google Drive. All credential files can be found in the `Creds` folder.

#### Setting up `.env`
In the top level directory of the project, create a new file called `.env` (the leading `.` is important) and paste in the text from the `env` file in the `Creds` folder.

#### Setting up `serviceCredentials.json`
Download the `serviceCredentials.json` from the `Creds` folder.

From the top level directory of the project, navigate to `storage\app` and copy or move the `serviceCredentials.json` to this directory.

#### Setting up `cacert.pem`
Download the `cacert.pem` from the `Creds` folder.

Place this file in the following location:
`<php install location>\extras\ssl`

Make sure to replace `<php install location>` with the full path to your install. If you used the instructions above to install PHP then it will likely be located at `C:\PHP`

Afterwards, modify your `php.ini` file to include `curl.cainfo = "<php install location>\extras\ssl\cacert.pem"` after the `[PHP]` tag. Again, remember to replace `<php install location>` with the full path to your install.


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