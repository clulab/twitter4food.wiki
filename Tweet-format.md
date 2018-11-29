# Tweet format

The two segments of the project, `edu.arizona.sista.twitter4food` and `org.clulab.twitter4food`, have different tweet formats. The former (`e.a.s.t`) treats each tweet as independent, and so records user details with each tweet. The latter (`o.c.t`) assumes multiple tweets per user, and so reduces redundancy by recording each user's information only once.

## `o.c.t` format

The first line of the file is the number of accounts in the file. This is useful for sanity checks.

```
<number of accounts>
```

Each account begins with a 4-line summary of the account itself.

```
<user handle>	<user label>
<user handle>	<user ID>	<user name>	<number of tweets>
<user language>	<user URL>	<user location>
<user description>
```

Yes, the user handle is recorded twice. `<user location>` is the user supplied text field that may contain useful information such as a city name, or less useful information such as "Mordor". 

The tweets for the account follow. Each tweet occupies two lines only, with the first being reserved for tweet metadata and the second for tweet text. Newlines within the tweet are normalized to spaces. `<tweet datetime>` is in the Java Date format `EEE MMM dd HH:mm:ss zzz yyyy`. The URLs attached to the tweet are separated by a `|` character. In practice, the URLs are normalized to `<URL>` in the text, because Twitter's mandatory shortening service will render these uninterpretable in any case.

```
<tweet ID>	<tweet datetime>	<tweet language>	<tweet URLs>
<tweet text>
```

For example, here is a complete file containing a single user with handle `bob` and the label `M`.

```
1
bob	M
bob	10203510581	Bob Exampleman	2
en	https://twitter.com/bob	Exampleville, USA
Just an exemplary person with exemplary tweets.
3009831102018	Sun Mar 27 17:27:48 EST 2016	en	https://twitter.com/UtilityLimb/status/181116301698273281
Just setting up my twittr account <URL>
3009841487199	Mon Mar 28 13:09:45 EST 2016	en	https://zombo.com/|https://homestarrunner.com
how do I change the egg help <URL> <URL>
```

## `e.a.s.t` format

Each tweet is independent, so the format contains the author's user information associated with each tweet.

The first two lines are reserved for metadata, first user and second tweet metadata. `<tweet geolocation>` is latitude and longitude if available, `NIL` otherwise. `<tweet place>` is a representation of Twitter's "Place" data, in the format `<type>/<label>/<country>/<shape>/<latitude>|<longitude>/<latitude>|<longitude>/<latitude>|<longitude>/<latitude>|<longitude>`.

```
<user handle>	<user name>	<user ID>	<user location>	<follower count>	<UTC offset>	<time zone>	<user account datetime>	<user language>
<tweet datetime>	<tweet geolocation>	<tweet place>
```

The third line is for the tweet text.

```
<tweet text>
```

For example, here is a complete file containing two tweets that happen to belong to the same author. This information is the closest equivalent to the `o.c.t` example.

```
bob	Bob Exampleman	10203510581	Exampleville, USA	56	-14400	Eastern Time (US & Canada)	Tue Dec 28 15:09:43 EST 2011	en
Sun Mar 27 17:27:48 EST 2016	40.72951349|-73.99820105	city/Manhattan, NY/US/Polygon/40.679548|-74.047285/40.882214|-74.047285/40.882214|-73.907/40.679548|-73.907
Just setting up my twittr account https://twitter.com/UtilityLimb/status/181116301698273281
bob	Bob Exampleman	10203510581	Exampleville, USA	56	-14400	Eastern Time (US & Canada)	Tue Dec 28 15:09:43 EST 2011	en
Mon Mar 28 13:09:45 EST 2016	42.90842506|-72.29079813	city/Swanzey, NH/US/Polygon/42.805443|-72.388987/42.911321|-72.388987/42.911321|-72.222513/42.805443|-72.222513
how do I change the egg help https://zombo.com/ https://homestarrunner.com
```
