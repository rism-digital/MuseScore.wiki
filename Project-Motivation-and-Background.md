Adding MEI support to MuseScore is a collaboration between the [Digital and Cognitive Musicology Lab (DCML)](https://github.com/DCMLab) at the École polytechnique fédérale de Lausanne (EPFL) and the [Répertoire international des sources musicales (RISM) Digital Center](https://github.com/rism-digital) in Bern, Switzerland.

## People

The lead developer on this project is [Laurent Pugin](https://github.com/lpugin) at the RISM Digital Center. Laurent also leads development on [Verovio](https://github.com/rism-digital/verovio), a music notation engraving library. 

In addition, several other people are involved. From EPFL, [Johannes Hentschel](https://github.com/johentsch) and [Yannis Rammos](https://github.com/yrammos) are providing support in testing and product verification. [Prof. Martin Rohrmeier](https://people.epfl.ch/martin.rohrmeier) is providing administrative and funding support. From the RISM Digital Center, [Andrew Hankinson](https://github.com/ahankinson) is providing liason support with both the MEI and the MuseScore communities.

## Motivation

One of the main areas of research within the DCML is corpus studies, using large amounts of encoded notation. They maintain a large number of encodings entered using MuseScore, but are using the MEI format in their analysis and publishing toolchain. The current workflow of exporting to MusicXML and then converting to MEI has resulted in a number of problems in the quality of their analysis data, due in some part to ambiguities in the MusicXML format itself. A direct export to MEI from MuseScore will resolve these issues.

However, this is not the first attempt at supporting MEI in MuseScore. Members of the MEI community met with MuseScore developers in 2011, and again in 2013, where there was some support by the MuseScore development team but predicated on the MEI community providing funding for developing the software. Despite several efforts, including an unsuccessful Google Summer of Code application in 2021, this funding was not available. In the spring of 2023 some funding was made available through the DCML, and the current project was launched as a partnership between the RISM Digital Center and DCML.

There is an identified need within the larger MEI community for graphical notation editor support. Currently the application of choice that is used by a number of projects is the [Sibelius MEI Export Plugin](https://github.com/music-encoding/sibmei). This is used by many projects, including several of the current "Collected Edition" projects of notable composers, as they prepare their digital editions. With the increasing cost of Sibelius, and the decreasing quality of their software, however, many of our community members are looking for alternate solutions. 

In January of 2023 we released an interim solution in the [MuseScore MEI Plugin](https://github.com/rism-digital/musescore-mei). This uses the MuseScore 3 plugin API, and a web service running Verovio, to do a network-based conversion. This was well received by the MEI community, and as a proof-of-concept convinced us that there is a larger audience for MEI support in MuseScore.

## MEI Basic

The goal is to provide "round trip" import and export of MEI from MuseScore. We are targeting the "MEI Basic" form of MEI, so called because it has been designed by the MEI community as a smaller, more limited subset of the larger MEI specification. MEI Basic is targeted at implementers of notation software for the purposes of supporting notation interchange. MEI v5, due to be released in summer 2023, is the version of MEI that will be written by MuseScore.

## Impact on MuseScore and Long-term Sustainability

We anticipate minimal impact on the MuseScore codebase itself. The import / export code is held in the `src/importexport/mei` directory, following the conventions established by the other formats supported by MuseScore. The code introduces no new external dependencies to the MuseScore build itself.

Our hope is that, by establishing a robust test suite we can also support MEI import / export going forward, including through updates to MuseScore, to assist the MuseScore community in maintaining this contribution. 

In the course of developing this, several "nice to have" enhancements to MuseScore data structures have been identified as potential changes. If there is a willingness to explore these changes, we would be happy to assist in their implementation:

 1. Support for unique IDs for notation objects. MEI provides the facility for adding unique IDs to notation objects through the use of the `xml:id` attribute. These IDs are used for storing references to notes, or groups of notes, in encoded notation so that they can be referred to outside of the encoding itself. However, in MuseScore there is no way to preserve these IDs so that they can be written back to the file on export. Adding an `_id` attribute to notation data objects in MuseScore (or another solution) would assist in "round-trip" preservation of these IDs so that references are not lost between import and export through MuseScore. (There is an [open discussion](https://github.com/orgs/musescore/discussions/16606) about this on the MuseScore GitHub page.)

 2. Expanded metadata support. MEI has extensive metadata support, allowing our users to provide information about the encoded notation, including things such as encoding tools used, transformations, edit history, etc. as well as the standard Composer / Lyricist metadata already supported by MuseScore. In our current implementation we preserve this metadata "as-is" within a custom metadata field in the MuseScore file, but we would be happy to explore alternate implementations that allow metadata preservation or even additional metadata support within MuseScore.