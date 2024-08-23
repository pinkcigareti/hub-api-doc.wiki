# `/api/{{ver}}/appliance/firmware-id`

## Description

Get appliance firmware id.

## Supported methods

* **[GET]**

## Response

### Status code
* **200 OK** - Body contains firmare id json object.
* **404 Not Found** - No appliance is connected at the moment. Body is empty.
### Body

* `type`: **number** | Device type (model) id.
* `num`: **object** | Device production number.
* * `year`: **number** | Year of production.
* * `ser`: **number** | Device production (serial) number within year.
* `ver`: **object** | Firmware major | minor version.
* * `major`: **number** | Firmware major version.
* * `minor`: **number** | Firmware minor version.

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

# `/api/{{ver}}/appliance/power-status`

## Description

Get appliance power status.

## Supported methods

* **[GET]**

## Response

### Status code
* **200 OK** - Body contains power status json object.
* **404 Not Found** - No appliance is connected at the moment or device does not support power status functionality.
### Body

* `minCode`: **number** | Device dependent power minimal code.
* `curCode`: **object** | Device dependent power current code.
* `maxCode`: **number** | Device dependent power maximum code.
* `flags`: **object** | Power flags.
* * `battery`: **boolean** | Device is powered by battery.
* * `mains`: **boolean** | Auxiliary power is present.
* * `charging`: **boolean** | Device is charging.
* * `fastCharging`: **boolean** | Device is fast charging.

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


# `/api/{{ver}}/appliance/dir/list`

## Description

Get appliance directory items in specified path.

## Supported methods

* **[GET]**

## Query params
* path - Absolute path to directory. If not present, root directory "/" will be listed

## Response

### Status code
* **200 OK** - Body contains array of FsItemResult json objects.
* **404 Not Found** - No appliance is connected at the moment or device does not support dir listing functionality.
### Body
* `result`: **number** - Fs operation result.
### Optional fields, only present if fs operation succeded.
* `item`: **object** - Item system item structure.
* * `size`: **number** - Item size in bytes.
* * `fts`: **number** - Item time stamp in esDT format.
* * `attrs`: **object** - Item attributes.
* * * `readOnly`: **boolean** - Item is read only.
* * * `hidden`: **boolean** - Item is hidden.
* * * `volumeLabel` : **boolean** 
* * * `directory` : **boolean** - Item is a directory.
* * * `archive` : **boolean** - Item is an archive.
* * `name`: **string** - Item name

### Note 
* To convert device power codes to battery percent, use this formula ```percent = (100 * (curCode - minCode)) / (maxCode - minCode) ```

### Example 

