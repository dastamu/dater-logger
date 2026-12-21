# dater-logger
> Simple logger units

## Get
```sh
git clone https://github.com/dastamu/dater-logger
```
## Install
```sh
# boot-dater-logger
sudo cp boot-dater-logger.service /etc/systemd/system/.

# gui-dater-logger
mkdir -p ~/.config/systemd/user
cp gui-dater-logger.service ~/.config/systemd/user/.
```
## Run
```sh
# boot-dater-logger
sudo systemctl daemon-reload
sudo systemctl enable --now boot-dater-logger.service

# gui-dater-logger
systemctl --user daemon-reload
systemctl --user enable --now gui-dater-logger.service
```
## Read
```sh
cat /var/log/boot-dater-logger.txt
```
