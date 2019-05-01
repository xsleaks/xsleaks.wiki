# Examples of XS-Searches that happened in the real world.

## 2018
| Date | Author |  Impact | Tags | URL | 
| :--: | :----: |  :----: | :--: | :-: |
| 08/15 | [Ron Masas] | Leaking user's age and gender | [Response Size] | [link](https://www.imperva.com/blog/a-bug-in-chrome-gives-bad-actors-license-to-play-20-questions-with-your-private-data/) |
| 09/18 | [NTT svlab] | Leaking Twitter user's identity | [Request Timing] | [link](http://www.ntt.co.jp/news2018/1807e/180718a.html) |
| 11/13 | [Ron Masas] | Leaking likes from Facebook | [window.length] | [link](https://www.imperva.com/blog/facebook-privacy-bug/) |
| 11/19 | [Luan Herrera]| Leaking vulnerable source code | [Cache Timing] | [link](https://medium.com/@luanherrera/xs-searching-googles-bug-tracker-to-find-out-vulnerable-source-code-50d8135b7549) |

## 2019
| Date | Author |  Impact | Tags | URL | 
| :--: | :----: |  :----: | :--: | :-: |
| 02/09 | [Cris Staicu] | Twitter ID confirmation | [Error Events] | [link](https://hackerone.com/reports/329957) |
| 03/04 | [Tom Anthony]| Facebook ID confirmation | [Error Events] | [link](http://www.tomanthony.co.uk/blog/facebook-bug-confirm-user-identities/) |
| 03/07 | [Ron Masas] | Facebook Messages leak | [window.length] | [link](https://www.imperva.com/blog/mapping-communication-between-facebook-accounts-using-a-browser-based-side-channel-attack/) |
| 03/20 | [Ron Masas] | Google Photos location history leak | [Request Timing] | [link](https://www.imperva.com/blog/now-patched-google-photos-vulnerability-let-hackers-track-your-friends-and-location-history/) |
| 03/21 | [@terjanq] | Google Books leakage | [XSS Filters] [window.length] | [link](https://medium.com/@terjanq/google-books-x-hacking-29c249862f19) | 
| 04/19 | [@terjanq] | Protected Tweets exposure | [history.length] | [link](https://hackerone.com/reports/491473) |


<!-- Tags -->
[XSS Filters]:https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#xss-filters
[window.length]:https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#frame-count
[history.length]:https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#history-length
[Error Events]: https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#error-events
[Cache Timing]: https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#cache-timing
[Request Timing]: https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#request-timing
[Response Size]: https://github.com/xsleaks/xsleaks/wiki/Browser-Side-Channels#size

<!-- Authors -->
[@terjanq]: https://twitter.com/terjanq
[Tom Anthony]: http://www.tomanthony.co.uk/blog/
[Luan Herrera]: https://twitter.com/lbherrera_
[Ron Masas]: https://twitter.com/ronmasas
[Cris Staicu]: https://www.linkedin.com/in/crstaicu/
[NTT svlab]: http://www.ntt.co.jp/svlab/e/
