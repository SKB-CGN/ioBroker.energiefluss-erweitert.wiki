If you want to style elements depending on their RAW value, you can use the '**Override depending on value**' mode on the extended tab inside the element configuration bar.

Hit the button, to open up the JSON dialog and enter dependencies as follows:
### Example with one dependency:

```json
{
    ">1000": {
        "fontFamily": "Comic Sans MS",
        "fontSize": 14,
        "fill": "#FF0000"
    }
}
```

This will format a text element with font-size 14px, fontFamily Comic and the fill color will be FF0000 (red).

All possible CSS properties can be applied, but please note, that they are sometimes include a minus, which you need to remove.
Means: font-family becomes fontFamily, animation-direction becomes animationDirection and so on.

Complete CSS properties can be found here: https://www.w3schools.com/cssref/index.php

You can add more dependencies seperated with a comma. See next section.


### Example with 2 dependencies:
```json
{
    ">1000": {
        "fontFamily": "Comic Sans MS",
        "fontSize": 14,
        "fill": "#FF0000"
    },
    "<1000": {
        "fontFamily": "Times New Roman",
        "fontSize": 16,
        "fill": "#538ea3"
    }
}
```

Please note, that you can also use '>=' and '=' as conditions, which allows you more flexibility.

Do not use double '==' as they are needed for comparing "trueness" of a value and might not work properly.
