## How can I pick 1 or 2 options

in PHP
```lang=php
$validator = new ArrayValidator(
    1,
    2,
    new EnumValidator(['one', 'two', 'three', 'four'], true),
    true,
    false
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