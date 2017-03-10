See OpenJDK 8 builds at https://launchpad.net/~openjdk-r/+archive/ubuntu/ppa

```
sudo -E add-apt-repository ppa:openjdk-r/ppa
sudo apt-get update
sudo apt-get install openjdk-8-jdk -y
```

Change default Java versions to use in Ubuntu with:
```
sudo update-alternatives --config java
```