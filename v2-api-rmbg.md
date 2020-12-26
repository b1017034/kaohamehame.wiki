## params

JSON

```
{
  'buf': <binary>
}

```

## response

```
{
"img":  "img binary",
 "ellipses": [
    {
      "points": {
        "x":  0.0,
        "y":  0.0
      },
      "axis" :{
        "long_axis": 0.0,
        "short_axis": 0.0
      },
      "radian": 0.0
    }
  ]
}

```

### example

```
{
  "ellipses": [
    [
      [
        1059.38818359375, 
        1344.510498046875
      ], 
      [
        196.59983825683594, 
        217.18658447265625
      ], 
      70.622802734375
    ], 
    [
      [
        562.0269775390625, 
        1033.2406005859375
      ], 
      [
        92.41641998291016, 
        101.40332794189453
      ], 
      117.44862365722656
    ]
  ], 
  "img": "/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAIBAQEBAQIBAQECAgICAgQDAgICAgUEBAMEBgUGBgYFBgYGBwkIBgcJBwYGCAsICQoKCgoKBggLDAsKDAkKCgr/2wBDAQICAgICAgUDAwUKBwYHCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgoKCgr/wAARCAbtCTwDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL...
}
```