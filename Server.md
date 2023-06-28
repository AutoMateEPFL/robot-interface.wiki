# Wlan

The connection to the server is done with the wpa_supllicant.conf file provided by epfl. 

``` bash
ctrl_interface=/var/run/wpa_supplicant
network={
  ssid="epfl"
  key_mgmt=WPA-EAP
  proto=WPA2
  eap=PEAP
  identity="gaspar@epfl.ch"
  password="my_password"
  anonymous_identity="anonymous@epfl.ch"
  phase2="auth=MSCHAPV2"
  ca_cert="/etc/ssl/certs/DigiCert_Global_Root_CA.pem"
  subject_match="CN=radius.epfl.ch"
  priority=8
}
``` 

To secure those file with private credentials run.

``` bash
chmod 600 /etc/wpa_supplicant.conf
``` 

When the server connects to wlan add the following two lines to crontab, crontab can be opened with `sudo crontab -e`.

``` bash
@reboot wpa_supplicant -c /etc/wpa_supplicant.conf -i wlan0
@reboot dhclient wlan0
``` 