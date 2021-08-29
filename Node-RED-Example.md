I am using Node-RED to configure the homebridge and do some tests with MQTT.

## response from homebridge
![hb](https://github.com/vojj/BoatControl/blob/main/images/hb_response.png)

## add service EngineStart
![hb](https://github.com/vojj/BoatControl/blob/main/images/hb_startengine.png)

Topic: homebridge/to/add
Payload:
```
{
    "name": "StartEngine",
    "service": "Switch"
}
```
With On/Off, you will be able to test the connection and reaction.

## add service Speed1
![](https://github.com/vojj/BoatControl/blob/main/images/hb_speed1.png)

Topic: homebridge/to/add
Payload:
```
{
    "name": "Speed1",
    "service_name": "Speed1",
    "service": "Lightbulb",
    "Brightness": "default"
}
```

With On/Off, you will be able to test the connection and reaction.

## add service Speed2
Topic: homebridge/to/add
Payload
```
{
    "name": "Speed2",
    "service_name": "Speed2",
    "service": "Lightbulb",
    "Brightness": "default"
}
```

## add service SpeedAll
Topic: homebridge/to/add
Payload
```
{
    "name": "SpeedAll",
    "service_name": "SpeedAll",
    "service": "Lightbulb",
    "Brightness": "default"
}
```


