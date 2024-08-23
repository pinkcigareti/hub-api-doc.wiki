# Base Appliance API


## `/api/{{ver}}/appliance/firmware-id`

## Description

Get appliance firmware id.

## Supported methods

* **[GET]**

## Response

### Status code
* **200 OK** - Body contains firmare id json object.
* **404 Not Found** - No appliance is connected at the moment. Body is empty.
### Body

* `type` **number** - Device type (model) id.
* `num` **object** - Device production number.
* * `year` **number** - Year of production.
* * `ser` **number** - Device production (serial) number within year.
* `ver` **object** - Firmware major | minor version.
* * `major` **number** - Firmware major version.
* * `minor` **number** - Firmware minor version.

### Example 

[eKologger ](https://eco-e.ru/produkcziya/mikroklimat/ekologger-thpv/) device(type 11) with serial number 00087-2024 and firmware version 4.0 is connected to HUB.

``` json
{
   "type": 11,
   "num" : 
    {
      "year": 2024,
      "ser" : 87
    }
    "ver":
    {
       "major": 4,
       "minor": 0
    }
}
```

## `/api/{{ver}}/appliance/power_status`

## Description

Get appliance power status.

## Supported methods

* **[GET]**

## Response

### Status code
* **200 OK** - Body contains power status json object.
* **404 Not Found** - No appliance is connected at the moment or device does not support power status functionality.
### Body

* `minCode` **number** - Device dependent power minimal code.
* `num` **object** - Device dependent power current code.
* `year` **number** - Device dependent power maximum code.
* `flags` **object** - Power flags.
* * `battery` **boolean** - Device is powered by battery.
* * `mains` **boolean** - Auxiliary power is present.
* * `charging` **boolean** - Device is charging.
* * `fastCharging` **boolean** - Device is fast charging.

### Note 
* To convert device power codes to battery percent, use this formula ```percent = (100 * (curCode - minCode)) / (maxCode - minCode) ```

### Example 

Appliance current battery percent is 50, has external power and charging.

``` json
{
   "minCode": 0,
   "curCode": 50,
   "maxCode": 100,
   "flags" : 
   { 
      "battery": false,
      "mains": true,
      "charging": true,
      "fastCharging": false
   }
}
```


