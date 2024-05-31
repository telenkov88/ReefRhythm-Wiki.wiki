![Screenshot 2024-05-31 130959](https://github.com/telenkov88/ReefRhythm-Wiki/assets/26632086/38dc3185-d2fe-432f-be4e-2b2280ae78a6)


# On MQTT broker pump will publish(dcda0c10c060 unique id of controller)
## 1. Status:
/ReefRhythm/dcda0c10c060/status
Connected/Disconnected

## 2. Firmware version:
/ReefRhythm/dcda0c10c060/version
v1.1.17-develop-20240531-d28ca09

## 3. Free memory:
/ReefRhythm/dcda0c10c060/free_mem
{"free_mem": 7600}
Where 7600 - current free memory in KB

## 4. IP:
/ReefRhythm/dcda0c10c060/ip
192.168.254.146

## 5. Host Name(mdns):
/ReefRhythm/dcda0c10c060/hostname
doser-dev

## 6. Uptime:
/ReefRhythm/dcda0c10c060/uptime
2230 seconds

## 7. Dosing statistic:
/ReefRhythm/dcda0c10c060/pump{X}

Where X - ID of pump from 1 to 9

{"dose": 75.0, "id": 1, "remain": 3850.0, "storage": 4000, "name": "Pump 1"}

* id: pump id
* Dose: last dose
* remain: amount of reagent in storage left
* Storage: volume of storage
* Name: given name of pump

![image](https://github.com/telenkov88/reefrhythm-smartdoser/assets/26632086/5770175d-9328-425d-bef8-8dcf432befa5)



# Command for pump control:
## 1) Dose amount in mL in duration seconds:

/ReefRhythm/dcda0c10c060/dose

data in JSON:
{"id":1, "amount":2, "duration":60, "direction":1}
* Where id- id of pump 1-9
* amount: amount of mL to dose
* duration: dosing duration in seconds
* Direction: 1 for clockwise, 0 for counter-clockwise

## 2) Rotate motor with RPM in duration seconds:

/ReefRhythm/dcda0c10c060/run

data in JSON:
{"id":1, "rpm":2, "duration":60, "direction":1}
* Where id- id of pump 1-9
* rpm: revolution per minute
* duration: dosing duration in seconds
* Direction: 1 for clockwise, 0 for counter-clockwise

## 3) Stop Pump:
/ReefRhythm/dcda0c10c060/stop

data in JSON:
{"id":1}
* Where id- id of pump 1-9



## 3) Refill Pump Storage:
/ReefRhythm/dcda0c10c060/refill

data in JSON:
{"id":1}
* Where id- id of pump 1-9