# Welcome to the RaspberryPi wiki!

[How to initialize Raspberry Pi with network on first boot without keyboard, screen and cable. Even with WiFi!](https://medium.com/a-path-to-pi/adding-ssh-and-wifi-to-a-headless-raspberry-pi-3-fresh-install-54be6634716e#.abypglzhr) Understand the principle, modify to your needs.

### Recommended software to install for Smart home use:
`sudo pip install Adafruit_GPIO`



***

# Problems and solutions

When Raspberry pi keeps the IP and stops network communication:
You can clear that buffer by reading from it (cat /dev/xconsole), but then it'll fill up again over time. You can also remove a bit of configuration to stop that buffer being used.

As root edit the /etc/rsyslog.conf file and remove the following lines from the bottom of the file.
    `daemon.*;mail.*;\`
        `news.err;\`
        `*.=debug;*.=info;\`
        `*.=notice;*.=warn       |/dev/xconsole`


(you could also comment them out by putting a # at the start of the lines)

You can then restart the rsyslog service with
CODE: SELECT ALL
sudo systemctl restart rsyslog.service
