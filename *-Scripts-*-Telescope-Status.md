# Telescope Status
| **description** | adds TeleScope info to customer panel |
| ---: | :--- |
| **install/source** | [:floppy_disk:](https://github.com/tuxfre/esko-SC-scripts/raw/master/ServiceCloud%20Telescope%20Status.user.js "Install the script") • [:page_with_curl:](https://github.com/tuxfre/esko-SC-scripts/blob/master/ServiceCloud%20Telescope%20Status.user.js "See the source") |
| **status** | working fine |
| **config** | Use the gear icon (![gear](https://cloud.githubusercontent.com/assets/600530/14376563/931162ae-fd6a-11e5-9846-54ecfea1b443.png)) next to the customer code in the top right info panel |
| **tested OK with** | Safari + TM  / Firefox + GM |
| **known limitations**|  depending on how you access the case view the lights might not show, it always works from the case list |
| **note 1**|  If you adjust the settings, please use the reload function from your browser (CMD+R or CTRL+R) in order for the new settings to be taken into account. |
| **note 2**|  If you find a case where the leds are grey but there is a report please [open an issue](https://github.com/tuxfre/esko-SC-scripts/issues/new "open an issue") mentioning the case number and the link to the report |

When you click on a customer code, you will see a popup menu with shortcuts to more informations about this customer:
![popup](https://cloud.githubusercontent.com/assets/600530/14459367/c5dd4004-00b7-11e6-9cfa-f49380b64ce9.png)

You can also configure (using the gear icon ![gear](https://cloud.githubusercontent.com/assets/600530/14376563/931162ae-fd6a-11e5-9846-54ecfea1b443.png)) which view of the licensing system you want to see by default when clicking the third link (License overview, Activated licenses, Certificate licenses (dongles) or Forced deactivations).