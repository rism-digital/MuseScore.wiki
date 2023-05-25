# General code organization

The code organization for the MEI exporter and importer follows the code organization of other import/export implementations in MuseScore, such as MusicXML or Braille. Most of the code is in the `./src/importexport/mei` directory.

The MEI exporter and importer uses the LibMEI code generator integrated in [Verovio](https://github.com/rism-digital/verovio). LibMEI generates C++ code for elements, attribute classes and data types directly from the MEI Schema.

The code for the MuseScore MEI exporter and importer code is based on a reduced set of MEI elements and attributes, the MEI Basic customization. It is in `./src/importexport/mei/libmei`.

## Re-generating the LibMEI code

The LibMEI code for the MEI import/export is in the MuseScore repository and does not have to be generated. However, if there are some changes that have been made to MEI Basic and for which the LibMEI code needs to be adjusted, it should not be edited by hand. The code should be re-generated with the new version of MEI Basic.

[TODO] Add documentation for the code generation

## Code structure

The code is organized around three main C++ classes. The `MeiExporter` and `MeiImporter` classes, and the `MeiConverter` class. The `mu::engraving::Score` is passed to the constructor to these classes.

In addition to these classes, there are also the `MeiWriter` and `MeiReader` classes inheriting from the `mu::project::INotationWriter` and `mu::project::INotationReader` respectively. Theses two classes simply create one instance of an `MeiExporter` or `MeiImporter` and call the `write()` and `read()` methods with the appropriate file names to write or read.

The `MeiExporter` class is the `mu::engraving::Score` object is parsed and where corresponding `libmei` objects are created and added to the tree. The `MeiImporter` is the mirror of it. It parses the MEI tree and create MuseScore object and builds the `mu::engraving::Score`. In other words, these classes focus on the high level structural aspect of the export and the import.

Element-level conversion is regrouped in the `MeiConverter` class mirroring methods. For example, converting a clef from and to MEI will look like:
```c++
static engraving::ClefType clefFromMEI(const libmei::Clef &meiClef, bool &warning);
static libmei::Clef clefToMEI(engraving::ClefType clef);
```

 With this approach, atomic writing and reading conversion can be kept side-by-side, making it much easier to implement full round-tripping. That is, to ensure that files exported to MEI from MuseScore can be re-imported, but will also yield the same output if re-exported again.
