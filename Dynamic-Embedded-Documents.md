# Dynamic Embedded Documents
Using mongodb allows us to use `Dynamic Embedded Documents`. The reason we want to use this is because it allows us to be very flexible about creating new hardware categories.

The way it works is that we have a `Hardware model` which is an `DynamicEmbeddedDocument`. We also have a `Category model` which contains a list named products of `Hardware` objects. A `Dynamic Embedded Document` allows us to specify a number of fields every `hardware object` should have and on top of that it can have several other fields.

`Category` also has a `product_schema` field. This allows us to specify per category what a product of that category should look like. This way it doesn't matter if you add a motherboard or a cooler. As long as it validates against the schema they're both valid `Hardware` objects.