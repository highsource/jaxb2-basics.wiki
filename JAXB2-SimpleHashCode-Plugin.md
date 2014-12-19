# JAXB2 HashCodeEquals Plugin #

Adds deep, reflection-free, runtime-free `hashCode()` methods to the schema-derived classes.

This plugin also handles `JAXBElement`s and, arrays and primitive types to generate the best possible `hashCode()` methods.

Unlike the [[JAXB2 HashCode Plugin]], this plugin does not require runtime libraries. But at the same time the generated methods do not accept locators or strategies.

## Usage ##

* Activate the plugin using the `-XsimpleHashCode` switch.

See [[Using JAXB2 Basics Plugins]].

## Example ##

* [Example of the generated code](https://gist.github.com/highsource/facf68ce12a4eca50d5c)
* See the [[`po-simple` sample project|Sample Project po-simple]]
* See the following [[test project|https://github.com/highsource/jaxb2-basics/tree/master/tests/simple-hashCode-equals-01]] for usage example.