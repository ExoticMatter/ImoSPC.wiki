# ImoSPC API

ImoSPC provides methods giving you both basic playback controls as well as more “sophisticated” features such as fairly accurate time-telling, seeking, volume controls, getting SPC metadata, and detecting playback state changes.

(under construction)

## Functions

#### ImoSPC.init(*options* = null)

#### ImoSPC.open(url : string, *options* = null)

#### ImoSPC.play(track : ImoSPC.Track, startAt : number = 0)

#### ImoSPC.play(playlist : ImoSPC.Playlist, *track* : ImoSPC.Track | number = 0, *startAt* : number = 0)

#### ImoSPC.pause() : boolean

#### ImoSPC.unpause() : boolean

#### ImoSPC.stop() : boolean

#### ImoSPC.time() : number

#### ImoSPC.getVolume() : number

#### ImoSPC.setVolume(volume : number)

## Classes

### ImoSPC.Track

#### Track.play(*startAt* : number = 0)

#### Track.pause() : boolean

#### Track.unpause() : boolean

#### Track.stop() : boolean

#### Track.time() : number

### ImoSPC.Playlist

#### Playlist.play(*track* : ImoSPC.Track | number = 0, *startAt* : number = 0)

#### Playlist.pause() : boolean

#### Playlist.unpause() : boolean

#### Playlist.stop() : boolean

### ImoSPC.InitEvent

### ImoSPC.LoadEvent

### ImoSPC.PlayStateEvent

## Enumerations

## Events

#### init : ImoSPC.InitEvent

#### initerror : ImoSPC.InitEvent

#### load : ImoSPC.LoadEvent

#### loaderror : ImoSPC.LoadEvent

#### playstatechange : ImoSPC.PlayStateEvent

#### ImoSPC.addEventListener(type : string, listener : Function)

#### ImoSPC.removeEventListener(type : string, listener : Function)

Adds and removes an event listener, respectively. Event listeners are called in the order they are added, and they are removed in the reverse order; i.e. when a single listener is added twice and removed once, the second listener will be removed.

`listener` must be a function.
