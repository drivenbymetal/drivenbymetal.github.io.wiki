
## Installing dependencies
Before compiling Wazuh from sources, you need to install the required build tools and libraries for the destination operating system. This section covers the essential development tools, compilers, and build utilities needed to compile the Wazuh manager successfully.

```
apt-get update
apt-get install python3 gcc g++ make libc6-dev curl policycoreutils automake autoconf libtool libssl-dev procps build-essential
```

CMake 3.18 installation

```
curl -OL https://packages.wazuh.com/utils/cmake/cmake-3.18.3.tar.gz && tar -zxf cmake-3.18.3.tar.gz && cd cmake-3.18.3 && ./bootstrap --no-system-curl && make -j$(nproc) && make install
cd .. && rm -rf cmake-*
```

## Installing the Wazuh manager
This section walks you through downloading the Wazuh source code, compiling it, and running the installation wizard to set up the Wazuh manager on your system.

1. Download and extract the latest version:
```
curl -Ls https://github.com/wazuh/wazuh/archive/v4.14.1.tar.gz | tar zx
cd wazuh-4.14.1
```
2. If you have previously compiled for another platform, clean the build using the Makefile in `src/`:
```
make -C src clean
make -C src clean-deps
```
3. Run the `install.sh` script. This will display a wizard to guide you through the installation process using the Wazuh sources:
> **Warning** If you want to enable the database output, check out the [Alert management](https://documentation.wazuh.com/current/user-manual/manager/alert-management.html#configuring-database-output) section before running the installation script.
```
./install.sh
```
The initial run might take some time as it downloads and processes the [vulnerability detection](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/index.html) content. To speed up this process, you can set the `DOWNLOAD_CONTENT` environment variable to `y` beforehand. The adjusted command downloads a pre-prepared database during installation.
```
DOWNLOAD_CONTENT=y ./install.sh
```
4. When the script asks what kind of installation you want, type `manager` to install the Wazuh manager:
```
1- What kind of installation do you want (manager, agent, local, hybrid, or help)? manager
```
> During the installation, users can decide the installation path. Execute the ./install.sh script and select the language, set the installation mode to manager, then set the installation path (Choose where to install Wazuh [/var/ossec]). The default installation path is /var/ossec. A commonly used custom path is /opt.

> **Warning** Be extremely careful not to select a critical installation directory if you choose a different path than the default. If the directory already exists, the installer will ask to delete the directory or proceed by installing Wazuh inside it.
5. The installer asks if you want to start Wazuh at the end of the installation. If you choose not to, you can start it later with:
```
systemctl start wazuh-manager
```
## Installing other Wazuh components
Once the Wazuh manager is installed from source, you can install the Wazuh indexer, Filebeat, and the Wazuh dashboard by following the [Installation guide](https://documentation.wazuh.com/current/installation-guide/index.html). The Wazuh indexer and dashboard are excluded from the installation from sources procedure, as they rely on pre-built packages.

[documentation](https://documentation.wazuh.com/current/getting-started/index.html)

