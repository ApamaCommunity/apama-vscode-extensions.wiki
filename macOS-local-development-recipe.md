#### Advanced macOS setup

An alternative for users wanting a more permament installation would be use [lima](https://github.com/lima-vm/lima) to create a x86 Debian VM, and to follow the instructions in "Using a WSL installation on Windows" to configure the environment. 

To create a Debian x86 VM using Lima:

```
limactl create --name debian-x86 --arch x86_64 --rosetta template://debian-12
```

To connect to your Lima VM using VS Code, run the following command, and then connect to "lima-debian-x86" using the "Remote SSH" extension. ([Source](https://github.com/lima-vm/lima/discussions/1890) for this information).

```
echo -e "\nInclude ${LIMA_HOME:-$HOME/.lima}/debian-x86/ssh.config" >> ~/.ssh/config
```
