These sites are known to use [AudioContext](https://developer.mozilla.org/en-US/docs/Web/API/AudioContext) which does not yet supports changing the output device. This [has been proposed in September of 2022](https://webaudio.github.io/web-audio-api/#dom-audiocontext-setsinkid-domstring-or-audiosinkoptions-sinkid) but is not guarantied to be added to the Web Audio API specification, not do we know when such a feature might get released, or require special support for each site.

You may consider these sites as **unsupported** until further notice.

* FocusMate
* SoundCloud
