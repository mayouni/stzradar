# Khat Al-Bilad: a driving game on ten real Yemeni roads, made in about a day

```json
{
  "id": "2027-01-02-khat-albilad-a-game-on-real-roads",
  "date": "2027-01-02",
  "title": "Khat Al-Bilad: a driving game on ten real Yemeni roads, made in about a day",
  "kind": "release",
  "summary": "Osama Almamari, a software engineer, published an Arabic driving game that runs in the browser, on ten real roads of Yemen: streets of Sana'a, the coasts of Aden and Mukalla, mountain passes. The author says that it took one day, with Claude Code, as a first experience of making games. The lines of the roads, their heights, the names and the outlines of the buildings come from open maps; cars, walls and music are made by the program. Radar opened it: about 1.2 megabytes arrive, and the car drives a second later. Three habits are worth keeping: the game says what is real and what is estimated, the map data carries its own licence beside that of the code, and a small automatic driver tries the roads before the player does.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "developer",
    "maintainer",
    "learner",
    "user"
  ],
  "notice": {
    "developer": "Write a driver for your own game: it follows the map to each place and reports arrived, stuck or too late. It finds the blocked gate before a player does.",
    "maintainer": "Code and map data have two licences. Here the code is MIT, and the roads taken from OpenStreetMap are under ODbL: cite the source, and share a changed version of the data under the same licence.",
    "learner": "A road that you know makes a good first project: the map gives its line, and you build the rest. Note beside each part whether it was measured or imagined.",
    "user": "The game opens in a browser, on a phone or a computer, with an internet connection. It is in Arabic, from right to left."
  },
  "areas": [
    "zindara",
    "atelier",
    "testoor"
  ],
  "domains": [
    "learning",
    "interfaces",
    "code"
  ],
  "concerns": [
    "clarity",
    "trust",
    "cost"
  ],
  "actions": [
    {
      "area": "testoor",
      "do": "Keep for the work on agentic testing: a small automatic user that walks the whole product and reports, for each place, arrived, stuck or too late.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    }
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {
      "title": "Khat Al-Bilad (the game)",
      "url": "https://khat-albilad.almamari.dev",
      "by": "Osama Almamari",
      "read": "2027-01-02"
    },
    {
      "title": "khat-albilad (code and road data)",
      "url": "https://github.com/OsamaAlmamri/khat-albilad",
      "by": "Osama Almamari",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of the game, in Arabic",
      "url": "https://lnkd.in/p/dd7T48iY",
      "by": "Osama Almamari",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "game",
    "arabic",
    "openstreetmap",
    "browser",
    "coding-agents",
    "maps"
  ]
}
```

## What happened

On January 2, 2027, Osama Almamari published **Khat Al-Bilad** (خط البلاد), a three-dimensional driving game in Arabic. The player
chooses a real road of Yemen and one of sixteen vehicles, then drives among traffic, by day, by night, in rain or fog.

The author had seen many posts about such games and wanted to break the fear of making one. The result is presented as one day of work with
Claude Code. The code is open, under the MIT licence.

Radar opened the game in a browser on a laptop. About 1.2 megabytes were received, the menu was there in a second, and the
first street drove at about 31 images per second, in a window, during a measurement of six seconds.

## How a real road enters a game

1. **The line** of the road comes from OpenStreetMap, the free map of the world, and its height from a radar survey made from space.
2. **The line is adapted to a car.** The map marks a hairpin bend as a sharp point. The program opens it just enough for a car to turn,
   keeps the two arms of the bend apart, and prints how far each point has moved.
3. **The line is checked by eye** on a satellite picture, with a page made for this purpose. The author asks those who know a road to
   report its errors.
4. **Everything else is made by the program**: buildings on their real outlines, shops, trees, sounds, music.

Nine road files weigh about 2 megabytes. They fit, with the whole game, in one page.

## Three habits worth keeping

- **Real and estimated are written apart.** The page of the game says: lines, heights, names and outlines come from the sources; the number of
  floors, the faces of the buildings and the palm groves are estimates. A player who knows the street knows what to expect.
- **Two licences, two files.** The code is free under MIT. The roads belong to a shared database, whose licence asks for the credit, and
  for the same freedom in any changed version. Many projects mix the two.
- **A driver that tests.** For the two university campuses, a small program finds its way to each faculty and drives there. It reports: arrived, stuck at this
  place, or too late, with the time spent off the road. This is a test of the whole game, written in a few lines.

## What to know before copying it

- It needs a connection: the drawing library and the letters come from other addresses, and a counter of visits is present.
- The automatic driver covers the two campuses; the other eight roads rely on the eye.
- Most of the code sits in one file with very long lines. An agent reads it easily, and a person with more effort.

## Why it matters to Softanza

- **The place is the lesson.** A child who drives through the streets of their own city learns its names and its shape. The same data
  exists elsewhere: in one second, Radar received from the free map the 362 roads of Sidi Bou Said, in Tunisia, and its neighbourhood, 248 of them with an Arabic
  name, then 1,203 buildings.
- **Arabic came first here**, from right to left, with letters made for it, and the result looks natural.
- **The first step has become small.** One person, without experience of games, went from an idea to a public game in days. What remains
  scarce is taste, knowledge of the place, and checking.

## What it prepares for later

A learner could choose a street, receive its real line, and build a world on it: first the road, then the trees, then the rules. Each
layer is a lesson of geography, of geometry and of programming, and the learner can show it to a person who lives there.

## What we do

- Keep the automatic driver among the forms of test for the agentic age.
- Look again by 2027-07-02.

## Sources

- [The game](https://khat-albilad.almamari.dev)
- [The code and the road data](https://github.com/OsamaAlmamri/khat-albilad), MIT for the code, ODbL 1.0 for the data
- [The announcement](https://lnkd.in/p/dd7T48iY), in Arabic
- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL
