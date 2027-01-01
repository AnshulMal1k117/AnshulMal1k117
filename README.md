![Anshul Malik · Android, web and backend development · Kotlin, Node.js, .NET and React](./assets/skyline.svg)

Hi, I’m **Anshul Malik** 👋 I’m a software engineer working on backend integrations. I like figuring out what happens when a request arrives twice, a service takes too long to respond, or a record is missing a field.

Outside work, I build Android apps and web tools. I’m also getting into game development, with a soft spot for old-school top-down 2D games.

## Why I built a URL shortener twice

I wanted to see how changing the database would change the way I wrote the same feature. Here are two decisions you can trace in the code.

**[Node.js + Redis](https://github.com/AnshulMal1k117/url-shortener) · Where does the link live?**  
The code itself determines which Redis instance stores the URL. A redirect uses the same calculation to find it again. Links expire after an hour by default. [See how the app picks a shard](https://github.com/AnshulMal1k117/url-shortener/blob/master/index.js#L17-L26)

**[ASP.NET Core + SQL Server](https://github.com/AnshulMal1k117/UrlShortener) · What if the code is taken?**  
The app checks each eight-character code against existing links using Entity Framework Core. If it finds a match, it tries again, up to 12 attempts. [See the collision check](https://github.com/AnshulMal1k117/UrlShortener/blob/master/UrlShortener/Controllers/HomeController.cs#L107-L130)

## Apps I’ve built

<img align="right" width="64" src="./assets/harmony.svg" alt="">

### [Harmony](https://github.com/AnshulMal1k117/Harmony) · Android music player

Search the music on your phone, build playlists and control playback while browsing. Harmony keeps tracks with missing tags in your library and labels the missing details “Unknown.”

`Kotlin` `MediaStore` · [Scan the music library](https://github.com/AnshulMal1k117/Harmony/blob/master/app/src/main/java/com/example/harmony/MainActivity.kt#L397-L456)

<img align="right" width="64" src="./assets/editor.svg" alt="">

### [Code Editor](https://github.com/AnshulMal1k117/code-editor) · Six languages in the browser

Run JavaScript, TypeScript, Python, Java, C# or PHP. When a run fails, the editor tells you whether the request timed out, hit a rate limit or ran into a problem with the execution service.

`React` `Monaco Editor` · [Handle execution errors](https://github.com/AnshulMal1k117/code-editor/blob/main/src/api.js#L21-L51)

<img align="right" width="64" src="./assets/meals.svg" alt="">

### [DietTracker](https://github.com/AnshulMal1k117/DietTracker) · Meal log

Set a calorie goal and see what’s left as you log each meal. Pick a date to review your protein, carbs and fat for that day.

`C#` `ASP.NET Core MVC` · [Load a daily summary](https://github.com/AnshulMal1k117/DietTracker/blob/master/DietTracker/Controllers/HomeController.cs#L17-L22)

<details>
<summary>More projects</summary>

[YouTube Data](https://github.com/AnshulMal1k117/YoutubeData) · Android video search  
[WeatherApp](https://github.com/AnshulMal1k117/WeatherApp) · Windows weather app in C#  
[Debate Master](https://github.com/AnshulMal1k117/FInalDebate) · AI debate practice with adjustable difficulty

</details>
