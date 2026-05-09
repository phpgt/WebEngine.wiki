- Explain how MPA is the "traditional" way of rendering web applications.
- Explain the SPA architecture and the benefits it provides.
- Explain the tradeoffs when using SPA.
- Explain how WebEngine uses MPA model but can be enhanced with [[fluid user experience]].

## Strengths of the multi-page model

- Better alignment with browser behaviour.
- Simpler state handling.
- Better first-load characteristics for many applications.

## Where Rich Interactivity Still Fits

- Progressive enhancement.
- Partial updates. Explain how this is traditionally done with background fetch to API, then page is built up on the client - can lead to state being out-of-sync with the server. 
- User experience is clunky with MPE, but a [[fluid user experience]] can be added without breaking the rule of [[distinct logic authority]].
- Explain that WebEngine is not anti-JavaScript.
- Explain that WebEngine prefers using JavaScript where it adds value rather than rebuilding the whole app around it.

*****

Read about how a [[fluid user experience]] library is shipped by default in WebEngine.
