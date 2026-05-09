![enclosure](img/enclosure.jpg){width=75%}

### Configuration files
- chrony : `/etc/chrony/chrony.conf`
- gpsd : `/etc/default/gpsd`
- linuxptp : `/etc/linuxptp/ptp4l.conf`
- systemd services : `/etc/systemd/system/ptp_nic_coalesce.service`, `/etc/systemd/system/ptp4l.service`, `/etc/systemd/system/phc2sys.service`
- GPS HAT config :  `/boot/firmware/config.txt`
- core isolation : `/boot/firmware/cmdline.txt`

### Packages
`chrony`, `gpsd`, `linuxptp`
```bash
sudo apt install chrony gpsd linuxptp
```

### systemd services
`ptp_nic_coalesce.service`, `ptp4l.service`, `phc2sys.service`
```bash
sudo systemctl enable --now ptp_nic_coalesce.service ptp4l.service phc2sys.service
```

### 3D printed enclosure
The design is based on: https://learn.adafruit.com/pi-5-case/cad-files.