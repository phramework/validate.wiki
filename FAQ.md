## How can I pick 1 or 2 options

in PHP
```lang=php
$validator = new ArrayValidator(
    1, //minItems
    2, //maxItems
    new EnumValidator(['one', 'two', 'three', 'four'], true), //Items
    true, //uniqueItems
    false //additionalItems
);
```

```lang=json
{
    "type": "array",
    "minItems": 1,
    "maxItems": 2,
    "additionalItems": false,
    "items": {
        "type": "enum",
        "enum": [
            "one",
            "two",
            "three",
            "four"
        ],
        "validateType": true
    },
    "uniqueItems": true
}
```