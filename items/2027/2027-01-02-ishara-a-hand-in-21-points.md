# Ishara: the Arabic sign alphabet, taught by a small network that reads 21 points of the hand

```json
{
  "id": "2027-01-02-ishara-a-hand-in-21-points",
  "date": "2027-01-02",
  "title": "Ishara: the Arabic sign alphabet, taught by a small network that reads 21 points of the hand",
  "kind": "release",
  "summary": "Ishara is a free page, under the MIT licence, where anyone can practise the Arabic sign alphabet. A 3D hand shows a letter, the learner copies it, and the camera checks it on the learner's own device. Google's hand finder turns the picture into 21 points, and a small network made for the project reads those points: 379,040 numbers, 1.5 megabytes. On 7,653 photos of people from another country, it reads 88.8 of 100. Its author also shows how a careless test would have given 94.9 in place of 89.5. Radar wrote the network's arithmetic again and found the same answers. Its tests show a hand may lean by 45 degrees with little loss, and that the network fits in a quarter of its size with every answer unchanged.",
  "stance": "learn",
  "relevance": "medium",
  "level": "info",
  "audiences": [
    "learner",
    "developer",
    "user",
    "maintainer"
  ],
  "notice": {
    "learner": "Open the page, type a word and copy each letter with your hand. Then open 'How it works' to see the network change its mind while your hand moves.",
    "developer": "When a ready-made tool can turn a picture into a few points, train on the points. The network becomes small enough to write by hand in 170 lines, with no library.",
    "user": "You can practise the alphabet with a camera and keep your picture on your device. Learn the signs themselves with deaf signers of your own country: alphabets differ.",
    "maintainer": "Split the examples by person and place before you measure. The same network gained 5.4 points from a careless split, and those points were false."
  },
  "areas": [
    "foundry",
    "zindara",
    "softanza"
  ],
  "domains": [
    "models",
    "learning",
    "web"
  ],
  "concerns": [
    "correctness",
    "sovereignty",
    "clarity"
  ],
  "actions": [
    {
      "area": "stzlib.intelligence",
      "do": "Propose a split of the examples by group (person, place, recording) when a small model is trained, with the result of both splits printed side by side.",
      "state": "routed",
      "dates": {
        "proposed": "2027-01-02",
        "routed": "2027-01-02"
      }
    },
    {
      "area": "zindara",
      "do": "Propose a lesson where learners train a small network on the points of their own hands, look inside it, and discover why the test must use other people.",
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
      "title": "Ishara (source code)",
      "url": "https://github.com/oussamatannir/ishara",
      "by": "Oussama Tannir",
      "read": "2027-01-02"
    },
    {
      "title": "Ishara: results and how they were measured",
      "url": "https://github.com/oussamatannir/ishara/blob/main/docs/RESULTS.md",
      "by": "Oussama Tannir",
      "read": "2027-01-02"
    },
    {
      "title": "Ishara (public page)",
      "url": "https://ishara-signs.vercel.app/",
      "by": "Oussama Tannir",
      "read": "2027-01-02"
    },
    {
      "title": "Announcement of Ishara",
      "url": "https://lnkd.in/p/d76YE8Xa",
      "by": "Oussama Tannir",
      "read": "2027-01-02"
    }
  ],
  "review_by": "2027-07-02",
  "tags": [
    "sign-language",
    "arabic",
    "small-model",
    "browser",
    "evaluation",
    "accessibility"
  ]
}
```

## What happened

On December 29, 2026, Oussama Tannir published Ishara, which means "sign" in Arabic. You type a word. A 3D hand shows its
first letter, you copy it in front of the camera, and the letter turns green when the sign is held long enough. If you make
another letter, the page names the letter it saw. The English alphabet is there too, and the page also works without a
camera, with example hands.

The work is done in two steps:

1. **Find the hand.** MediaPipe, a free tool from Google, gives the position of 21 points: the wrist and the joints of the
   fingers. The room, the light and the colour of the skin stay behind at this step.
2. **Read the sign.** A small transformer, the same family of network as the large language models, reads the 21 points as
   if they were the words of a sentence, and gives the odds of each of 32 signs.

The second network holds 379,040 numbers in 1.5 megabytes. Its author wrote its arithmetic by hand, in about 170 lines,
because a ready-made library would weigh ten times more than the network. The camera needs about 10 megabytes on the first
visit, most of it for the hand finder.

## The test is the best part

The training photos were taken in bursts: many pictures of the same person, in the same room, seconds apart. If they are
shuffled, near copies fall on both sides, and the network is examined on what it has already seen. So the author grouped
the photos by place and clothes, and kept each group on one side.

| How the photos were divided | Read right |
|---|---|
| At random | 94.9 of 100 |
| By place and clothes | 89.5 of 100 |
| Other people, in another country | 88.8 of 100 |

The careful figure announced the truth. The careless one promised 5 to 6 points too many.

Three other habits deserve to be copied. The final photos were scored once, after every choice was made. Simple methods
stand beside the network: a plain logistic regression already reads 87.2, so the reader knows what the network adds. And
the letters that fail are named: و is right in only 9% of the photos, because the second group of people turns the hand
down for it.

## What Radar tried

Radar wrote the network's arithmetic again, from its description, and compared it with the author's twelve reference
answers. The largest gap is under one millionth. Then it used the 128 example hands that come with the project:

| What was changed | Right, of 128 |
|---|---|
| Nothing | 123 |
| The hand leans by 45 degrees | 118 to 120 |
| The hand turns to the side by 45 degrees | 121 to 122 |
| The hand turns to the side by 60 degrees | 108 to 110 |
| The hand turns to the side by 90 degrees | 46 to 56 |
| A left hand is taken for a right hand | 33 |
| Each number stored in 8 bits, a quarter of the size | 123, with the same 128 answers |
| No network: the nearest of the 32 teaching hands | 55 |

These turns are calculated on perfect points; a real camera adds its own errors. Two things stand out. The network
tolerates an ordinary movement of the wrist. And when it is wrong on a hand seen from the side, it is often sure of
itself, so the page is right to ask the learner to copy the hand as it is shown.

On the public page, the program, the 3D hand and the network all came from the page's own address. The page's rules forbid
the browser to contact any other site.

## What is true, and what to keep in mind

The announcement is exact. Ishara reads single letters: sign languages are complete languages, with words, grammar and the
face. Its author calls it a practice aid, and says that a review by a deaf signer is the most useful next step. Sign
alphabets also differ between countries, so a Tunisian page would begin with Tunisian signers.

## Why it matters to Softanza

- **A small model can be very small when its input is well chosen.** Twenty-one points replace a whole picture. Many
  tasks have such a form: the joints of a body, the corners of a page, the notes of a sound.
- **A model is judged on people it has never met.** This holds for voices, handwriting and documents as much as for
  hands. Dividing by person, by place or by client belongs in the tool that trains, so that it happens each time.
- **A network that can be seen is a lesson.** The page shows the odds changing with the hand, then the four layers.
  A learner sees with their own fingers what a transformer does.

## What it prepares for later

An alphabet of a few hand signs could command a machine where the hands are busy or the room is noisy. The same recipe
serves: 21 points, a small network, a sign that must be held for a moment before it counts. Later, the same path could open
an assistant to people who sign, built with them.

## What we do

- Propose to the intelligence desk a split by group in the training tools, with both results printed (RADAR-FAIRSPLIT-01).
- Propose to Zindara a lesson built on the learner's own hand (RADAR-HANDLESSON-01).

## Sources

- [Ishara, source code](https://github.com/oussamatannir/ishara) (MIT licence), read at version ad7158d
- [Its results page](https://github.com/oussamatannir/ishara/blob/main/docs/RESULTS.md)
- [The public page](https://ishara-signs.vercel.app/)
- [The announcement](https://lnkd.in/p/d76YE8Xa)
