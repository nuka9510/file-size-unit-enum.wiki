# @nuka9510/file-size-unit-enum - Wiki

* file size unit enum

## Install

```shell
npm i @nuka9510/file-size-unit-enum
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/file-size-unit-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/file-size-unit-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum@latest/dist/esm/index.min.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/file-size-unit-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum@<specific-version>/dist/esm/index.min.mjs" }
  }
</script>
```

---

## Usage

* js

```js
fileSizeUnitEnum.IEC;
fileSizeUnitEnum.SI;
```

* mjs

```js
import { IEC, SI } from "@nuka9510/file-size-unit-enum";
```

* cjs

```js
const fileSizeUnitEnum = require('@nuka9510/file-size-unit-enum');

fileSizeUnitEnum.IEC;
fileSizeUnitEnum.SI;
```

---

## [Interfaces](https://github.com/nuka9510/file-size-unit-enum/wiki/Interfaces)

* **[fileSize](https://github.com/nuka9510/file-size-unit-enum/wiki/Interfaces#filesize)**

---

## [Classes](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes)

* **[FileSizeUnit](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#filesizeunit)**
  * [Constructor](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#constructor)
  * [Instance properties](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-properties)
  * [Instance methods](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-methods)
  * [Static methods](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-methods)
* **[IEC](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#iec)**
  * [Enum constants](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#enum-constants)
  * [Instance properties](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-properties-1)
  * [Instance methods](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-methods-1)
  * [Static methods](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-methods-1)
* **[SI](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#si)**
  * [Enum constants](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#enum-constants-1)
  * [Instance properties](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-properties-2)
  * [Instance methods](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-methods-2)
  * [Static methods](https://github.com/nuka9510/file-size-unit-enum/wiki/Classes#instance-methods-2)

---

## Example

```
┌── js
│  └── case_1.mjs
└── view
   └── case_1.html
```

* `js/case_1.mjs`

```js
import { IEC } from "@nuka9510/file-size-unit-enum";

class Case1 {
  constructor() {
    this.onFileChange = this.onFileChange.bind(this);

    document.querySelectorAll('[data-action="file-change"]')
            .forEach((...arg) => { arg[0].addEventListener('change', this.onFileChange); });
  }

  onFileChange(
    /** @type {Event} */ ev
  ) {
    /** @type {HTMLInputElement} */
    const target = ev.currentTarget,
    /** @type {HTMLParagraphElement} */
    fileListEl = document.querySelector('[data-name="file-list"]');

    fileListEl.innerHTML = [...target.files].map((...arg) => {
                                              const file = arg[0],
                                              iec = IEC.getDisplayUnit(file.size);

                                              return `${ file.name } | ${ file.size }${ IEC.B.unitShortName } | ${ iec.transFromBytes(file.size).size }${ iec.unitShortName }`;
                                            })
                                            .join('<br/>');
  }
}

new Case1();
```

* `view/case_1.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <input type="file" data-action="file-change" multiple>
  <p data-name="file-list"></p>
</body>
<script type="importmap">
  {
    "imports": { "@nuka9510/file-size-unit-enum": "https://cdn.jsdelivr.net/npm/@nuka9510/file-size-unit-enum/dist/esm/index.min.mjs" }
  }
</script>
<script src="../js/case_1.mjs" type="module"></script>
</html>
```