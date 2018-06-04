# Representative array mapping and trigger mapping

Today we using `$.` for `trigger mapping`(means current scope) and `array mapping`(to get current context value)

It has an issue when doing an array mapping in trigger mapping, it doesn't know it from a trigger or current array context.

Upon we discussed on Friday(June 1),  we will continue to use `$.` for trigger mapping but need find another way for array mapping

Several approach.

* $element
* $current
* $array
* $iterator

Take an example doing an array mapping inside a rest trigger.
```
{
    "mappings": {
        "input": [
            {
                "mapTo": "flowInputLevel1",
                "type": "array",
                "value": {
                    "fields": [
                        {
                            "from": "$.id",
                            "to": "$$['id']",
                            "type": "primitive"
                        },
                        {
                            "fields": [
                                {
                                    "from": "$.id",
                                    "to": "$$['id']",
                                    "type": "primitive"
                                },
                                {
                                    "from": "$.name",
                                    "to": "$$['name']",
                                    "type": "primitive"
                                }
                            ],
                            "from": "$.triggerOutputLevel2",
                            "to": "$$['flowInputLevel2']",
                            "type": "foreach"
                        },
                        {
                            "from": "$.name",
                            "to": "$$['name']",
                            "type": "primitive"
                        }
                    ],
                    "from": "$.body.triggerOutputLevel1",
                    "to": "flowInputLevel1",
                    "type": "foreach"
                }
            },
            {
                "mapTo": "rootField",
                "type": "expression",
                "value": "$.body.rootField"
            }
        ]
}
```