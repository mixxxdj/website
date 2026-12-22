title: Mixxx 2.6.0 Released
authors: Evelynne Veys
tags: 2.6, release announcement
comments: yes
date: 2026-12-21 15:35:27

#### Mixxx 2.6.0: A new stable version containing Stems, Library upgrades and much more.

We're excited to announce Mixxx 2.6.0!
This release finally brings Stem-file support to Mixxx, along with a substantial set of library improvements, waveform enhancements and workflow refinements that will benefit every DJ, music lover and sound enthusiast, whether you're working with Stems or not.

*(Update: Mixxx 2.6.1 is now available with a fix for a library search/playlist switching regression in 2.6.0.)*

##### What are Stems?

For those who need a small recap:
Stem containers hold the original track + its individual components, typically drums, bass, "other" (melody, guitar) & vocals.
Controls let you mute, solo, set the volume on individual Stems, or apply effects to each Stem independently.
Drop the bass out while keeping vocals and drums running. Layer effects on just the melody. Deconstruct a track live in ways that simply weren't possible before.

##### The history of Stems in Mixxx

Let's go back in time for a moment:
With [Antoine's newspost about Adding Stem mixing support to Mixxx](https://mixxx.org/news/2024-08-26-stem-mixing/) and the announcement of Mixxx 2.6 Beta, about 18 months ago in [Mixxx 2.6 beta Released](https://mixxx.org/news/2025-05-11-mixxx-2_6_beta-released/), we demonstrated the use of Stems with an example that made use of text.
In that example we visualized the use of 'Mute' and 'Effect' on a text example, at that time we called the use of Stems for a DJ a game-changer, that prediction was an understatement.
We adapted the example:

<div class="stemdemo">
  <style>
    .channel {
      margin-bottom: 10px;
    }
    .stemdemo {
      padding:1em;
      border:1px #555 solid;
      border-radius:8px;
      margin: 1em;
    }
    .channel button {
      margin-right: 10px;
    }
    .channel button:hover, .channel button:active {
      border-color: unset;
    }
    .channel button[state='true'] {
      color: var(--accent-color-hover);
    }
    .channel button.volume {
      width: 110px;          /* fixed width */
      text-align: center;
      box-sizing: border-box;
    }
    #output {
      font-family: monospace;
      white-space: pre-wrap;
      font-size: 28px;
      background-color: black;
      padding: 0.5em;
    }
    .c1 { color: #009E73; }
    .c2 { color: #D55E00; }
    .c3 { color: #CC79A7; }
    .c4 { color: #56B4E9; }

    #output.c1_mute .c1 { opacity: 0.2; }
    #output.c2_mute .c2 { opacity: 0.2; }
    #output.c3_mute .c3 { opacity: 0.2; }
    #output.c4_mute .c4 { opacity: 0.2; }

    #output.c1_fx .c1 { filter: blur(2.5px); }
    #output.c2_fx .c2 { filter: blur(2.5px); }
    #output.c3_fx .c3 { filter: blur(2.5px); }
    #output.c4_fx .c4 { filter: blur(2.5px); }

    /* volume states: tiny / small / normal / large / huge */
    #output.c1_vol_tiny   .c1 { font-size: 0.5em; }
    #output.c1_vol_small  .c1 { font-size: 0.75em; }
    #output.c1_vol_large  .c1 { font-size: 1.3em; }
    #output.c1_vol_huge   .c1 { font-size: 1.7em; }

    #output.c2_vol_tiny   .c2 { font-size: 0.5em; }
    #output.c2_vol_small  .c2 { font-size: 0.75em; }
    #output.c2_vol_large  .c2 { font-size: 1.3em; }
    #output.c2_vol_huge   .c2 { font-size: 1.7em; }

    #output.c3_vol_tiny   .c3 { font-size: 0.5em; }
    #output.c3_vol_small  .c3 { font-size: 0.75em; }
    #output.c3_vol_large  .c3 { font-size: 1.3em; }
    #output.c3_vol_huge   .c3 { font-size: 1.7em; }

    #output.c4_vol_tiny   .c4 { font-size: 0.5em; }
    #output.c4_vol_small  .c4 { font-size: 0.75em; }
    #output.c4_vol_large  .c4 { font-size: 1.3em; }
    #output.c4_vol_huge   .c4 { font-size: 1.7em; }

    #output span { transition: all 500ms ease; }
  </style>

  <div class="channel" data-channel="1">
    <button class="mute">Mute</button>
    <button class="volume" data-vol-state="normal">Volume</button>
    <button class="fx">Effect</button>
    Channel&nbsp;1&nbsp;Consonants&nbsp;+&nbsp;punctuation
  </div>
  <div class="channel" data-channel="2">
    <button class="mute">Mute</button>
    <button class="volume" data-vol-state="normal">Volume</button>
    <button class="fx">Effect</button>
    Channel&nbsp;2&nbsp;All&nbsp;'a'
  </div>
  <div class="channel" data-channel="3">
    <button class="mute">Mute</button>
    <button class="volume" data-vol-state="normal">Volume</button>
    <button class="fx">Effect</button>
    Channel&nbsp;3&nbsp;All&nbsp;'e'
  </div>
  <div class="channel" data-channel="4">
    <button class="mute">Mute</button>
    <button class="volume" data-vol-state="normal">Volume</button>
    <button class="fx">Effect</button>
    Channel&nbsp;4&nbsp;other&nbsp;vowels
  </div>

  <div id="output"></div>

  <script>
    const baseText = "Mixxx is proud to release version 2.6 with Stem support, we hope you'll all enjoy it.";

    function getCharChannel(char) {
      const lower = char.toLowerCase();
      if (lower === 'a') return 2;
      if (lower === 'e') return 3;
      if (/[aeiou]/.test(lower)) return 4;
      return 1;
    }

    const canvas = document.getElementById('output');

    // volume cycle order and labels
    const VOL_STATES = ["tiny", "small", "normal", "large", "huge"];
    const VOL_LABELS = {
      tiny:   "Volume ‹‹",
      small:  "Volume ‹",
      normal: "Volume",
      large:  "Volume ›",
      huge:   "Volume ››"
    };

    // remove any volume class for a given channel
    function clearVolumeClasses(channel) {
      VOL_STATES.forEach(s => canvas.classList.remove(`c${channel}_vol_${s}`));
    }

    document.querySelectorAll('div.channel button').forEach(
      b => b.addEventListener("click",
        function toggle() {
          const channel = this.parentElement.getAttribute("data-channel");

          if (this.className === "volume") {
            const cur = this.getAttribute("data-vol-state") || "normal";
            const idx = VOL_STATES.indexOf(cur);
            const next = VOL_STATES[(idx + 1) % VOL_STATES.length];

            clearVolumeClasses(channel);
            if (next !== "normal") {
              canvas.classList.add(`c${channel}_vol_${next}`);
            }
            this.setAttribute("data-vol-state", next);
            this.textContent = VOL_LABELS[next];
            return;
          }

          const state = this.getAttribute("state") !== "true";
          if (state) {
            canvas.classList.add(`c${channel}_${this.className}`);
          } else {
            canvas.classList.remove(`c${channel}_${this.className}`);
          }
          this.setAttribute("state", state);
        }
      )
    );

    canvas.innerHTML = '';
    for (let i = 0; i < baseText.length; i++) {
      const char = baseText[i];
      const channel = getCharChannel(char);

      canvas.innerHTML += `<span class="c${channel}">${char}</span>`;
    }
  </script>
</div>

##### Development trajectory of Stems in Mixxx

The time between those newsposts could be easily described as a rollercoaster:

- People started exploring the use of Stems.
- People started developing Stem-generators (tools to create Stem containers from an original track) based on different models and architecture.
- DJs developed their own tricks and workflow with Stems in their sets.
- Mixxx users asked for a lot of features regarding Stem-use.
- Mixxx contributors developed a lot of features regarding representation of Stems in waveform, controlling Stems, controlling effects etc.
- Mixxx beta users reported issues, regressions etc.

We took the time to combine all requests, development and above all: have the Stem-engine profoundly tested, double tested, triple tested ...

[![Loading a Stem-container]({static}/images/news/Mixxx_2_6_Release_Stem_Load_to.png)]({static}/images/news/Mixxx_2_6_Release_Stem_Load_to.png)

##### Stem features in Mixxx 2.6

Therefore we are very proud to present to our users the first official Mixxx release containing Stems-functionality and we're especially proud to do so in our 25th year of existence 🎉!

In Mixxx 2.6, Stem files load like any other track. Mixxx handles analysis automatically, detecting the individual stem streams and preparing them for playback.

- The engine has been extended to support multi-stream playback natively.
- The Rubberband stretcher engine (used for adapting the rate or key of the track) is extended with multithreaded processing keeping everything in sync.
- Each deck now features controls for every stem in your track (mute, volume and quick effects).
- The waveforms display stem information in an overlapping (all stems combined) or stacked mode (a separate mini waveform for each Stem).
- Controller support for stems is growing too: a lot of Mixxx users were keen on adding Stem support to their favourite controllers. The new Stem controls are also available for custom mappings through the controller preferences, so you can set up your own hardware "Your Way".


@Video(https://www.youtube.com/watch?v=yu5d2PH-awM)

in the videos of some of the DJ Contest candidates you can see the use of Stems, see [DJ Contest Round 1 on our forum](https://mixxx.discourse.group/t/25-years-of-mixxx-intergalactic-dj-contest-round-1-voting/34526/20) and [DJ Contest Final on our forum](https://mixxx.discourse.group/t/25-years-of-mixxx-intergalactic-dj-contest-final-voting/34647/2).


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

Check out more library changes in the [2.6 changelog/library](https://github.com/mixxxdj/mixxx/blob/main/CHANGELOG.md#library).


#### Waveform and Visual Updates

The waveform system received significant attention:

- A new rendergraph library now powers waveform rendering, improving performance and consistency.
- Minute markers appear on the horizontal waveform overview.
- Slip waveform visualization is now available in Textured/High Details mode.
- Markers on waveforms have improved appearance.
- Scaling of scrolling waveforms is now unified across types.
- The waveform preferences have been simplified and reorganized.

@Video(https://www.youtube.com/watch?v=lty_G5DOTfQ)

More waveform changes and visual updates in the [2.6 changelog/Waveforms](https://github.com/mixxxdj/mixxx/blob/main/CHANGELOG.md#waveforms).


#### New features and improvements.

- Hotcue improvements: You can now swap hotcues by dragging and dropping hotcue buttons in the skin.
- Auto-DJ gained some quality-of-life updates.
- Effects have been improved, with improved sound quality and usability.

As the complete list of new features and improvements is very long, please check out the changelog.


#### Community

As always, Mixxx is built by and for its community. This release represents countless hours of work from developers, designers, translators and testers from all around the world. Thank you to everyone for contributing, filing bug reports, testing builds!

Everybody can contribute to Mixxx. Did you find an error on the website, an incomplete subject in the manual, an error in translation?

Then please [Contribute](https://mixxx.org/get-involved/)!


We've got a lot of attention during the last year regarding our 25th Anniversary celebration: [get your Mixxx T-Shirts](https://shop.mixxx.org/).

Download [Mixxx 2.6](https://mixxx.org/download/) and spread the word about Mixxx DJ Software!

If you encounter any issues, please report them on our GitHub issue tracker. If you created something amazing with stems or just have a great mix to share: we'd love to hear (and see) about it.

#### 2.6.0 Changelog

The complete changelog can be found [here](https://github.com/mixxxdj/mixxx/blob/main/CHANGELOG.md).
