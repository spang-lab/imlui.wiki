# Steps

Installation of imlui consists of the following steps steps:

1. Install [R](https://cran.r-project.org/)
2. Linux/MacOS only: install the dependencies listed in [Dependencies](#dependencies)
3. Install the imlui R package by entering the following commands in an interactive R session:
   ```R
   if (!"devtools" %in% installed.packages()[, "Package"]) {
     install.packages(pkgs = "devtools", repos = c(CRAN = "https://cloud.r-project.org"))
   }
   devtools::install_github(repo = "toscm/imlui")
   ```

For details on how to start the IMLUI webapp after Installation see [[Usage]].

# Dependencies

Installation of imlui on Linux and MacOS requires a set of libraries to be available on your system. The names of the required libraries depend on the used package manager. Below you can see a list of supported package managers, together with some example operating systems, that use the respective package managers by default:

 * deb: Debian, Ubuntu, Mint
 * rpm: Fedora, Amazon Linux
 * brew: MacOS

The required set of installation commands for each package manager is shown in the following:

```bash
# deb
sudo apt update
sudo apt install -y libpq-dev libssl-dev libsodium-dev

# rpm
sudo yum update
sudo yum install -y postgresql-devel openssl-devel libsodium-devel

# brew
brew install libpq openssl libsodium
```
