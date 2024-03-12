## English
If you want to style elements depending on their RAW value, you can use the '**Override settings depending on value**' mode on the extended tab inside the element configuration bar.

Hit the button, to open up the JSON dialog and enter dependencies as follows:
### Example with one dependency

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

**Note:**  
All possible CSS properties can be applied to that list. Sometimes they include a minus, which you need to remove.
Means: font-family becomes fontFamily, animation-direction becomes animationDirection and so on.

Complete CSS properties can be found here: https://www.w3schools.com/cssref/index.php

You can add more dependencies seperated with a comma. See next section.

### Example with 2 dependencies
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

You can also use '>=' and '=' as conditions, which allows you more flexibility.

Do not use double '==' as they are needed for comparing "trueness" of a value and might not work properly.

<u>Please note:</u>  
The overrides will not return to the initial layout from itself. This means that if you have set a property for a value and it is exceeded or fallen below, you also have to set the opposite property for the respective exceedance or fall below.

### Special Overwrites 
It is also possible, to use special overwrites for elements. They even can contain javascript calculations, to change the value itself (including decimal places), the unit or the border of circles and rectangles. 

| Overwrite-Key | Explanation | Allows Javascript
| ------------- | ------------- | -------------
| value | Changes the value | yes
| unit | Changes the unit | yes
| default | Default values, if no condition is fulfilled | yes
| append | Appends different text to the value | no
| prepend | Prepends different text to the value | no
| borderfillcolor | Border color of the circle or rectangle depending on the value | no
| bordercolor | Base border color of the circle or rectangle | no
| fillcolor | Fill color of the circle or rectangle itself | no

#### Examples for special overwrites
##### With javascript code
```json
{
    ">=1000": {
        "unit": "kW",
        "value": "val => parseFloat(val/1000).toFixed(2)"
    },
    "default": {
        "unit": "W",
        "value": "val => val.toFixed(0)"
    }
}
```
Here, the unit is changed to 'kW' and the value is calculated as a float, with 2 decimal places, if the raw-value exceeds or is 1000.
If the value is below 1000, all things are set to the default key, which means a unit with 'W' and the value itself with no decimal places.

##### With colors and borders
```json
{
    ">0": {
        "borderfillcolor": "#FF0000",
        "bordercolor": "rgb(255,206,74)",
        "fillcolor": "#FF0000"
    },
    ">500": {
        "borderfillcolor": "rgb(255,206,74)",
        "bordercolor": "#000000",
        "fillcolor": "rgb(255,206,74)"
    },
    ">1000": {
        "borderfillcolor": "#A1D343",
        "bordercolor": "rgb(255,206,74)",
        "fillcolor": "#A1D343"
    }
}
```
In this case, the border of the circle or rectangle is styled in 3 ways. Over 0, over 500 and over 1000. With this, you get a nice colored border depending on the value. Useful for production circles or rectangles to visually show, that the production is low (red), average (yellow) or good (green).

## Deutsch
Wenn Sie Elemente abhängig von ihrem RAW-Wert formatieren möchten, können Sie den Modus "**Überschreiben Sie die Einstellungen je nach Wert**" auf der erweiterten Registerkarte in der Elementkonfigurationsleiste verwenden.

Klicken Sie auf die Schaltfläche, um den JSON-Dialog zu öffnen und Abhängigkeiten wie folgt einzugeben:
### Beispiel mit einer Abhängigkeit

```json
{
    ">1000": {
        "fontFamily": "Comic Sans MS",
        "fontSize": 14,
        "fill": "#FF0000"
    }
}
```
Dadurch wird ein Textelement mit der Schriftgröße 14 Pixel, der Schriftart Family Comic und der Füllfarbe FF0000 (rot) formatiert.

**Notiz:**  
Alle möglichen CSS-Eigenschaften können auf diese Liste angewendet werden. Manchmal enthalten sie ein Minus, das Sie entfernen müssen.
Bedeutet: font-family wird zu fontFamily, animation-direction wird zu animationDirection und so weiter.

Vollständige CSS-Eigenschaften finden Sie hier: https://www.w3schools.com/cssref/index.php

Sie können weitere Abhängigkeiten durch Komma getrennt hinzufügen. Siehe nächsten Abschnitt.

### Beispiel mit 2 Abhängigkeiten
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

Sie können auch „>=“ und „=“ als Bedingungen verwenden, was Ihnen mehr Flexibilität bietet.

Verwenden Sie kein doppeltes „==“, da es für den Vergleich der „Wahrheit“ eines Werts erforderlich ist und möglicherweise nicht ordnungsgemäß funktioniert.

<u>Bitte beachten Sie:</u>  
Die Überschreibungen kehren nicht von selbst zum ursprünglichen Layout zurück. Das heißt, wenn Sie eine Eigenschaft für einen Wert eingestellt haben und dieser über- oder unterschritten wird, müssen Sie auch die gegenteilige Eigenschaft für die jeweilige Über- oder Unterschreitung festlegen.

### Spezielle Ueberschreibungen  
Es ist auch möglich, spezielle Überschreibungen für Elemente zu verwenden. Sie können sogar Javascript-Berechnungen enthalten, um den Wert selbst (einschließlich Dezimalstellen), die Einheit oder den Rand von Kreisen und Rechtecken zu ändern. 

| Overwrite-Key | Explanation | Allows Javascript
| ------------- | ------------- | -------------
| value | Changes the value | yes
| unit | Changes the unit | yes
| default | Default values, if no condition is fulfilled | yes
| append | Appends different text to the value | no
| prepend | Prepends different text to the value | no
| borderfillcolor | Border color of the circle or rectangle depending on the value | no
| bordercolor | Base border color of the circle or rectangle | no
| fillcolor | Fill color of the circle or rectangle itself | no

#### Examples for special overwrites
##### Mit Javascript code
```json
{
    ">=1000": {
        "unit": "kW",
        "value": "val => parseFloat(val/1000).toFixed(2)"
    },
    "default": {
        "unit": "W",
        "value": "val => val.toFixed(0)"
    }
}
```
Here, the unit is changed to 'kW' and the value is calculated as a float, with 2 decimal places, if the raw-value exceeds or is 1000.
If the value is below 1000, all things are set to the default key, which means a unit with 'W' and the value itself with no decimal places.

##### With colors and borders
```json
{
    ">0": {
        "borderfillcolor": "#FF0000",
        "bordercolor": "rgb(255,206,74)",
        "fillcolor": "#FF0000"
    },
    ">500": {
        "borderfillcolor": "rgb(255,206,74)",
        "bordercolor": "#000000",
        "fillcolor": "rgb(255,206,74)"
    },
    ">1000": {
        "borderfillcolor": "#A1D343",
        "bordercolor": "rgb(255,206,74)",
        "fillcolor": "#A1D343"
    }
}
```
In this case, the border of the circle or rectangle is styled in 3 ways. Over 0, over 500 and over 1000. With this, you get a nice colored border depending on the value. Useful for production circles or rectangles to visually show, that the production is low (red), average (yellow) or good (green).