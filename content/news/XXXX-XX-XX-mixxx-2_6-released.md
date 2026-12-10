title: Mixxx 2.6.0 Released
authors: Evelynne Veys
tags: 2.6, release announcement
comments: yes
status: draft

#### Mixxx 2.6.0: A new stable version containing Stems, Library upgrades and much more.

We're excited to announce Mixxx 2.6.0!
This release finally brings Stem-file support to Mixxx, along with a substantial set of library improvements, waveform enhancements and workflow refinements that will benefit every DJ, music lover and sound enthusiast, whether you're working with Stems or not.

##### What are Stems?

For those who need a small recap:
Stem containers hold the original track + its individual components, typically drums, bass, "other" (melody, guitar) & vocals.
Controls let you mute, solo, set the volume on individual Stems, or apply effects to each Stem independently.
Drop the bass out while keeping vocals and drums running. Layer effects on just the melody. Deconstruct a track live in ways that simply weren't possible before.

##### The history of Stems in Mixxx

Let's go back in time for a moment:
With [Antoine's newspost about Adding Stem mixing support to Mixxx](https://mixxx.org/news/2024-08-26-stem-mixing/) and the announcement of Mixxx 2.6 Beta, about 18 months ago in [Mixxx 2.6 beta Released](https://mixxx.org/news/2025-05-11-mixxx-2_6_beta-released/), we demonstrated the use of Stems with an example that made use of text.
In that example we visualized the use of 'Mute' and 'Effect' on a text example, at that time we called the use of Stems for a DJ a game-changer, that prediction was an understatement.

[![Stem Text Example from 2.6 beta release]({static}/images/news/Mixxx_2_6_Release_Stem_Text_example.png)](https://mixxx.org/news/2025-05-11-mixxx-2_6_beta-released/)

##### Development trajectory of Stems in Mixxx

The time between those newsposts could be easily described as a rollercoaster:

- people started exploring the use of Stems
- people started developing Stem-generators (tools to create Stem containers from an original track) based on different models and architecture
- DJs developed their own tricks and workflow with Stems in their sets
- Mixxx users asked for a lot of features regarding Stem-use
- Mixxx contributors developed a lot of features regarding representation of Stems in waveform, controlling Stems, controlling effects etc.
- Mixxx beta users reported issues, regressions etc.

We took the time to combine all requests, development and above all: have the Stem-engine profoundly tested, double tested, triple tested ...

[![Loading a Stem-container]({static}/images/news/Mixxx_2_6_Release_Stem_Load_to.png)]({static}/images/news/Mixxx_2_6_Release_Stem_Load_to.png)

##### Stem features in Mixxx 2.6

Therefore we are very proud to present to our users the first official Mixxx release containing Stems-functionality and we're especially proud to do so in our 25th year of existence 🎉!

In Mixxx 2.6, Stem files load like any other track. Mixxx handles analysis automatically, detecting the individual stem streams and preparing them for playback.

- The engine has been extended to support multi-stream playback natively
- The Rubberband stretcher engine (used for adapting the rate or key of the track) is extended with multithreaded processing keeping everything in sync.
- Each deck now features controls for every stem in your track (mute, volume and quick effects).
- The waveforms display stem information in an overlapping (all stems combined) or stacked mode (a separate mini waveform for each Stem)
- Controller support for stems is growing too: a lot of Mixxx users were keen on adding Stem support to their favourite controllers. The new Stem controls are also available for custom mappings through the controller preferences, so you can set up your own hardware "Your Way".


@Video(https://www.youtube.com/watch?v=yu5d2PH-awM)

in the videos of some of the DJ Contest candidates you can see the use of Stems, see [DJ Contest Round 1 on our forum](https://mixxx.discourse.group/t/25-years-of-mixxx-intergalactic-dj-contest-round-1-voting/34526/20) and [DJ Contest Final on our forum](https://mixxx.discourse.group/t/25-years-of-mixxx-intergalactic-dj-contest-final-voting/34647/2)


#### Library Improvements

The library got a lot of attention in this release:

- Key color coding: the Key column can now be color-coded, with customizable palettes to match your workflow.
- Overview column: a new column shows a small waveform for each track, giving you a quick visual reference for your music.
- Search filters: search has become much more powerful. You can now filter by locked or constant BPM and specify more columns explicitly.
- Library scanning: Scans now show a progress bar and a summary popup when complete.
- Directory drag-and-drop: you can now drag and drop directories directly into the library.

Discover some of the new library features in the videos:

Key Colors

@Video(https://www.youtube.com/watch?v=AUBIIRUVYLc)

New search possibilities

@Video(https://www.youtube.com/watch?v=eB2AXQefr1c)

Overview Column

@Video(https://www.youtube.com/watch?v=XrlwE3TjPA8)

more library changes in the [2.6 changelog/library](https://github.com/mixxxdj/mixxx/blob/main/CHANGELOG.md#library)


#### Waveform and Visual Updates

The waveform system received significant attention:

- A new rendergraph library now powers waveform rendering, improving performance and consistency.
- Minute markers appear on the horizontal waveform overview.
- Slip waveform visualization is now available in Textured/High Details mode.
- Markers on waveforms have improved appearance.
- Scaling of scrolling waveforms is now unified across types.
- The waveform preferences have been simplified and reorganized.

@Video(https://www.youtube.com/watch?v=lty_G5DOTfQ)

more waveform changes and visual updates in the [2.6 changelog/Waveforms](https://github.com/mixxxdj/mixxx/blob/main/CHANGELOG.md#waveforms)


#### New features and improvements.

- Hotcue improvements: You can now swap hotcues by dragging and dropping hotcue buttons in the skin.
- Auto-DJ gained some quality-of-life updates.
- Effects have been improved, with improved sound quality and usability.

As the complete list of new features and improvements is very long, please check out the changelog.


#### Community

As always, Mixxx is built by and for its community. This release represents countless hours of work from developers, designers, translators and testers from all around the world. Thank you to everyone for contributing, filing bug reports, testing builds!

Everybody can contribute to Mixxx. Did you find an error on the website, an incomplete subject in the manual, an error in translation?

[Contribute](https://mixxx.org/get-involved/).


We've got a lot of attention during the last year regarding our 25th Anniversary celebration: [get your Mixxx T-Shirts](https://shop.mixxx.org/).

Download [Mixxx 2.6](https://mixxx.org/download/) and spread the word about Mixxx DJ Software!

If you encounter any issues, please report them on our GitHub issue tracker. If you created something amazing with stems or just have a great mix to share: we'd love to hear (and see) about it.

#### 2.6.0 Changelog

The complete changelog can be found [here](https://github.com/mixxxdj/mixxx/blob/main/CHANGELOG.md).
