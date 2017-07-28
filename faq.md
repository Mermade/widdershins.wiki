# Frequently Asked Questions

> How to restore the pre-v2.1.0 behaviour of not expanding the body / requestBody / AsyncAPI headers & payloads

You need to edit the affected templates to only output parameters where the data `depth` property is 0. To be expanded.

----