# heisig-hanzi-simplified

Anki Cards for the german Heisig-Books "Vereinfachte Hanzi lernen und behalten" 1 and 2.

# HowTo

TODO
- add keywords
- add story

# Anki Settings

Tested with [Anki](https://apps.ankiweb.net/) 26.08.1 and on the [AnkiMobile](https://itunes.apple.com/us/app/ankimobile-flashcards/id373493387) app.

TODO
- own settings for deck
- FSRS
- ...

# Stroke Animations

All files in stroke-animations were taken from the awesome [AnimCJK](https://github.com/parsimonhi/animCJK) (svgsZhHans folder).
Each animation file corresponds to the unicode code point for the character and is licensed under the ARPHIC PUBLIC LICENCE.
All SVGs were taken from the commit hash [ec5e17cca76c87587790bcbce5ea0b4d4fb753d6](https://github.com/parsimonhi/animCJK/tree/ec5e17cca76c87587790bcbce5ea0b4d4fb753d6).
# Anki Card layouts

## Front

```
{{Schlüsselwort}}

<p class=pinyin>{{Pinyin}}</p>

<hr>

{{#Erzählung}}
{{hint:Erzählung}}
{{/Erzählung}}
```

## Back

```
{{Schlüsselwort}}

<p class=pinyin>{{Pinyin}}<p>

<hr id=answer>

<p><span class=hanzi>{{Hanzi}}</span></p>

<div id="stroke-wrapper">
    <img id="stroke-svg" class="stroke-svg">
</div>

<div id="stroke-source" hidden>{{StrokeSVG}}</div>

<script>
(async () => {
    const img = document.getElementById("stroke-svg");
    const wrapper = document.getElementById("stroke-wrapper");
    const filename = document.getElementById("stroke-source").textContent.trim();

    let url;

    async function play() {
        if (url) URL.revokeObjectURL(url);

        const blob = await fetch(filename).then(r => r.blob());
        url = URL.createObjectURL(blob);
        img.src = url;
    }

    wrapper.onclick = play;
    play();
})();
</script>


{{#Primitivbedeutungen}}
<i>Primitivbedeutungen</i>: {{Primitivbedeutungen}}
{{/Primitivbedeutungen}}
```

# Anki Styling

The following css styles the cards:

- the hanzi is displayed in a large font on the back
- the svg-animation can be replayed by clicking/tapping on it
- the svg works in dark mode, too

```
.card {
 font-family: arial;
 font-size: 20px;
 text-align: center;
 color: black;
 background-color: white;
}

.hanzi {
  font-size: 3em;
}

.pinyin {
  font-style: italic
}

.stroke-svg {
    width: 220px;
    height: 220px;
}

#stroke-wrapper {
    cursor: pointer;
}

.nightMode #stroke-wrapper {
    filter: invert(1);
}
```

# Books

- [Heisig, James W. / Timothy W. Richardson / Robert Rauther: Vereinfachte Hanzi lernen und behalten 1](https://www.klostermann.de/epages/63574303.sf/de_DE/?ObjectID=16447852)
- [Heisig, James W. / Timothy W. Richardson / Robert Rauther: Vereinfachte Hanzi lernen und behalten 2](https://www.klostermann.de/epages/63574303.sf/sec90335550f4/?ObjectPath=/Shops/63574303/Products/9783465043232)


# TODO

- add book 2
- card types
- rename stroke animation files with a leading underscore to prevent Anki from deleting them OR reference them from the field in the csv
