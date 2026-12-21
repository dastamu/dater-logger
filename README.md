# dater-logger
> Simple logger units

## Get
```sh
git clone https://github.com/dastamu/dater-logger
```
## Install
```sh
sudo cp boot-dater-logger.service /etc/systemd/system/.
```
## Run
```sh
sudo systemctl daemon-reload
sudo systemctl enable --now boot-dater-logger.service
```
## Read
```sh
cat /var/log/boot-dater-logger.txt
```
