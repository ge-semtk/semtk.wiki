Import mapping wizard will create a default mapping based on the current nodegroup structure and returns.

## Nodegroup

Consider this example nodegroup with a chain and two links.  Names and the chain description are set to return.

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/import_wizard_nodegroup.jpg)

## Launch the wizard

The wizard can be launched on the **Map Input** tab using the **wizard** button:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/import_wizard_before.jpg)

## Using the wizard

The wizard appears:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/import_wizard_during.jpg)

Wizard fields:
* Columns:
    * **Build from nodegroup** will generate an input column for each returned item in the nodegroup

* Lookup Regex - this regex will be applied to data properties' bindings.  Any match will be used to look up it's "parent" class.

* Lookup Mode - the mode used for any lookups

## Results

Resulting lookup mapping:

![](https://github.com/ge-semtk/semtk/blob/master/documentationFiles/import_wizard_after.jpg)
