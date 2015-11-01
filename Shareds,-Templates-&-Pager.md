## Shareds
Shared elements called "shareds" are located in the addresses range 0x10000000 – 0x19999999. A shared is a simple piece of code that could be used in different screens. Implements code reusability and reduces the entropy.

Using: `<div class=”shared shr-X”></div>`, where X is a shared’s address.

## Templates
BitASM contains simple, not so powerful but useful template engine. Templates are located in the addresses range 0x20000000 – 0x29999999. Variants of data transfer:

`<div class=”template tmpl-X” data-vars=’{“var”:”value”}’>%asmDB-path%</div>`

The data-vars attribute provides a data transfer by simple JSON string. Also you can put in the div an asmDB path (see [asmDB](/aturbidflow/bitasm/wiki/asmDB) section).

### Variables
Variables are passed to a template through the ways described above. In the template the placeholders are described as a “percent pattern”: %varname%. 

### Repeats
`<div class=”repeat min-%min% max-%max%”> … </div>`

Everything inside a tag with class “repeat” will be repeated by each element in an array passed through %asmDB-path%. Also repeats provide an additional variable %index% for the current item index.

Classes “min-X” and “max-Y” provides a selection from the data given to a repeat where min <= data < max. Default is min-0 and max-[arr.length]

### IF-classes
There are two types of if-classes that could be used in templates.

1. `If-%var%` and `if-not-%var%`. Use with Boolean values or to check the emptiness of the value.
2. `If-%var%-%val%` and `if-not-%var%-%val%`. Use for comparing a variable with a specified value.

Using: `<li class=”if-enabled”> … </li><li class=”if-not-enabled”> … </li>`

### Subtemplates
Subtemplates are a way to use templates inside repeats. 

You can use it like a template: `<div class=”subtemplate tmpl-X”>%asmDB-path%</div>`

Or just put a content of another template without any preprocessing: `%template-X%`

Where X is always a template address code.

### Force template
By default templates are processed at screen assembly. But you can force templates processing on the app startup, for example to make a lot of the same screens with a different data.

Using: `<div class=”force-template”> … </div>`

And put an element that uses a template inside this.

## Pager
A powerful system for dividing a screen with a lot of data into several screens. 

Just define a pager, define a screen inside and a template inside the screen and you will get a necessary number of screens at the outlet.

Using:

    <div class=”pager” data=”%asmDB-path%” data-perpage=”%itemsPerPage%>
        <div class=”scr-some” id=”addr0x0XXXXXXX”>
            <div class=”template tmpl-Y” data-vars=”%JSON%”></div>
        </div>
    </div>

Each new screen will have the id increased by 1.

**Attention!** Templates in the pager are not fully functional because they can contain another templates inside. You can pass data to template only by data-vars.

### Variables
Pager provides additional variables:
* `%page%` - current page index
* `%prevPage%` - previous page index
* `%nextPage%` - next page index. If next page is out of the array, value will be “last”
* `%min%` - lower (inclusive) border for selection (use in repeats)
* `%max%` - higher (non-inclusive) border for selection (use in repeats)