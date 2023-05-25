# Implementation status for MEI support

## Input / output

### File opening 

Status ✅

MEI files can be imported from the `Open...` menu with a selection of `*.mei` files: 

<img width="639" alt="image" src="https://github.com/rism-digital/MuseScore/assets/689412/397c3e8c-ce50-4c63-a4f6-bd369851c092">

Previously opened MEI files appear in the file list with a dedicated `<xml> 🎵 MEI` file icon:

<img width="443" alt="image" src="https://github.com/rism-digital/MuseScore/assets/689412/69df21e0-d449-476c-b8e1-b2c1f5ccd60e">

The `Preferences` dialog includes a MEI checkbox option `Import MEI layout` (not implemented) in the `Import` section:

<img width="881" alt="image" src="https://github.com/rism-digital/MuseScore/assets/689412/bd71e7cf-f148-4b03-9f8c-10c021cbb58c">

### File saving 

Status ✅

MEI files can be saved through the `Export...` menu that includes an MEI section. The MEI section includes an option `Include page and system breaks` (not implemented) as well as the standard part extraction option:

<img width="804" alt="image" src="https://github.com/rism-digital/MuseScore/assets/689412/cc2bf69b-baa9-4316-a237-b70b6b533767">


### User feedback 

Status ✅

When possible, some feedback is provided when features cannot be imported. The feedback is shown in dialog that allows for the process to be continued if desirable:

<img width="514" alt="image" src="https://github.com/rism-digital/MuseScore/assets/689412/cb26cec3-5d9c-45e7-987f-209e6c58f10d">

Additional lower-level feedback might be provided in the logs

### Metadata 

Status ⚠️

The following metadata tags from the score properties are exported to the MEI header:
* Work title
* Arranger
* Composer
* Copyright
* Lyricist
* Translator

```xml
<meiHead>
    <fileDesc>
        <titleStmt>
            <title>Work title</title>
            <respStmt>
                <persName role="arranger">Arranger is me</persName>
                <persName role="composer">Composer is me</persName>
                <persName role="lyricist">Another lyricist</persName>
                <persName role="translator">Deepl</persName>
            </respStmt>
        </titleStmt>
        <pubStmt>
            <date isodate="2023-05-09-14:34:46" />
            <availability>
                <distributor>CC-By</distributor>
            </availability>
        </pubStmt>
    </fileDesc>
</meiHead>
```

:warning: The following tags are currently **not preserved** since no obvious place in MEI basic has been found:
* Creation date
* Platform
* Source

When importing and MEI file, the values in the MEI header (if found) as set back as score properties. The entire MEI header is also preserved. When exporting again to MEI, the original header is re-exported as such and the score properties are ignored. However, the original MEI header can be deleted from the score properties dialog.

### Command-line 

Status ✅

The conversion from and to MEI through the MuseScore is possible with standard MuseScore command-line options.

For example, converting a MuseScore file to MEI:
```bash
mscore file.mscz -o file.mei
```

Converting and MEI file to MuseScore:
```bash
mscore file.mei -o file.mscz
```

The option `-f` can also be added to by-pass score corruption warnings. 

## Core features

### General score structure

Status ✅

The score structure is encoded in the top-level `scoreDef` that is the first child of `score`.

Since there is not direct mapping of  part structure from MuseScore within the MEI `scoreDef`, the part structure is preserved through `label` and `labelAbbr` within `staffGrp` or `staffDef` elements.

Relevant tests:
* [score-01](https://github.com/rism-digital/musescore-mei-tests/tree/main/score-01/score-01.pdf)
* [score-02](https://github.com/rism-digital/musescore-mei-tests/tree/main/score-02/score-02.pdf)

Known limitations:
* Bar line spanning in MuseScore is defined on a staff level. In MEI, this is defined through `staffGrp@bar.thru`. The current implementation, the value for `@bar.thru` is determined by the spanning of the first staff, and only for the first level of nesting `staffGrp`. 

### Transposing information

Status ✅

Transposing information is encoded in `staffDef@trans.diat` and `staffDef@trans.semi`

Relevant tests:
* [transpose-01](https://github.com/rism-digital/musescore-mei-tests/tree/main/transpose-01/transpose-01.pdf)

### Measure numbering

Status ✅

Relevant tests:
* [measure-01](https://github.com/rism-digital/musescore-mei-tests/tree/main/measure-01/measure-01.pdf)
* [measure-02](https://github.com/rism-digital/musescore-mei-tests/tree/main/measure-02/measure-02.pdf)

Known limitations: the MuseScore barline type `Reverse final` does not exist in MEI, it is exported as double `dbl` barline

### Time signatures

Status ✅

Relevant tests:
* [time-signature-01](https://github.com/rism-digital/musescore-mei-tests/tree/main/time-signature-01/time-signature-01.pdf)
* [time-signature-02](https://github.com/rism-digital/musescore-mei-tests/tree/main/time-signature-02/time-signature-02.pdf)

### Key signature

Status ✅

Relevant tests:
* [key-signature-01](https://github.com/rism-digital/musescore-mei-tests/tree/main/key-signature-01/key-signature-01.pdf)

### Clefs

Status ✅

Relevant tests:
* [clef-01](https://github.com/rism-digital/musescore-mei-tests/tree/main/clef-01/clef-01.pdf)

### Notes (including grace notes) and rests

### Tuplets and beaming

### Ending and repeat signs (jumps such as D.S. or D.C.)

### Tempo markings

### Dynamics (ff, s.p, sfz etc.)

### Fermata

### Figure bass and chord labels

### Additional text directives

### Slurs and ties

## Additional features

### Note articulation (stacc.)

### Ornaments such as mordents and turns

### Ottava lines

### Hairpins