I am using Node-RED to configure the homebridge

## add service EngineStart
Topic: homebridge/to/add
Payload:
```
{
    "name": "StartEngine",
    "service": "Switch"
}
```

## add service Speed1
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


