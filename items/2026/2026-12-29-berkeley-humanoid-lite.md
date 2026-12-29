# Berkeley Humanoid Lite: a walking robot with printed gears, for less than 5,000 dollars

```json
{
  "id": "2026-12-29-berkeley-humanoid-lite",
  "date": "2026-12-29",
  "title": "Berkeley Humanoid Lite: a walking robot with printed gears, for less than 5,000 dollars",
  "kind": "release",
  "summary": "A team at the University of California, Berkeley publishes the complete plans of a small humanoid robot: 0.8 m tall, 16 kg, 22 motors, and parts for 4,312 dollars at 2025 prices in the United States. Its gears and its body come from an ordinary 3D printer. It learned to walk in a simulator, and the same small neural network then drove the real robot, 25 decisions per second on a mini PC. Radar read the paper and the control program, and draws one lesson for every machine that obeys a program: a motor should trust an order only while the order is fresh.",
  "stance": "learn",
  "relevance": "medium",
  "level": "advice",
  "audiences": ["developer", "learner", "maintainer"],
  "notice": {
    "developer": "When a program sends orders to a motor, number each decision. Let the motor count a new number as a sign of life, and take its safe position when the numbers stop.",
    "learner": "You can start with one motor instead of a whole robot. The Berkeley team uses a single printed actuator in class, to show how a gear trades speed for force.",
    "maintainer": "Test the stop in two ways: cut the cable, then freeze the deciding program while the cable keeps working. The second test finds what the first one hides."
  },
  "areas": ["harobanda-edge", "harobanda", "zindara"],
  "domains": ["devices", "learning", "code"],
  "concerns": ["trust", "cost", "clarity"],
  "actions": [
    {"area": "harobanda-edge", "do": "when a machine's brain sends its sign of life to its motors, tie that sign to each new decision, with a number and a duration, and test a frozen brain on a working cable", "state": "routed", "dates": {"proposed": "2026-12-29", "routed": "2026-12-29"}}
  ],
  "status": "routed",
  "confidence": "read",
  "sources": [
    {"title": "Demonstrating Berkeley Humanoid Lite: An Open-source, Accessible, and Customizable 3D-printed Humanoid Robot", "url": "https://arxiv.org/abs/2504.17249", "by": "Yufeng Chi and others, University of California, Berkeley", "read": "2026-12-29"},
    {"title": "Berkeley Humanoid Lite, the project's site", "url": "https://lite.berkeley-humanoid.org/", "by": "Hybrid Robotics, UC Berkeley", "read": "2026-12-29"},
    {"title": "berkeley-humanoid-lite, the repository", "url": "https://github.com/HybridRobotics/berkeley-humanoid-lite", "by": "Hybrid Robotics, UC Berkeley", "read": "2026-12-29"},
    {"title": "berkeley-humanoid-lite-lowlevel, the program that runs on the robot", "url": "https://github.com/HybridRobotics/berkeley-humanoid-lite-lowlevel", "by": "Hybrid Robotics, UC Berkeley", "read": "2026-12-29"},
    {"title": "Recoil motor controller, the program inside each motor", "url": "https://github.com/T-K-233/Recoil-Motor-Controller-BESC", "by": "T-K-233", "read": "2026-12-29"}
  ],
  "review_by": "2027-06-29",
  "tags": ["robotics", "3d-printing", "actuator", "safety", "watchdog", "open-hardware", "simulation"]
}
```

## What happened

Most humanoid robots are expensive, and their plans are kept private. In April 2025, a team at Berkeley published a small one that a laboratory, or a determined amateur, can build. The project was
presented at the RSS 2025 robotics conference. Its latest numbered version is of September 2025, and its latest change of March 2026.

| | |
|---|---|
| height and weight | 0.8 m, 16 kg |
| motors | 22: ten large, twelve small |
| computer | a mini PC with an Intel N95 processor, 129 dollars |
| battery | about 30 minutes |
| cost of the parts | 4,312 dollars in the United States, 3,236 in China, at the authors' 2025 prices |
| assembly | about three days, once the parts have arrived |

The program is under the MIT licence. The drawings and other files are under Creative Commons BY-SA 4.0: a changed version that is shared stays under the same terms.

## The idea that makes it cheap

An **actuator** is a motor with its gear and its electronics: it is what moves a joint. The 22 actuators make about 80% of the cost of this robot.

A motor turns fast with little force, and a gear exchanges speed for force. Metal gears of quality are expensive. Printed plastic ones break easily, because one or two small teeth carry all the load.

The team chose a **cycloidal gear**. A disc with rounded lobes rolls inside a ring, and many lobes push at the same time. The load is shared, so plastic is enough. The printed parts of a large actuator cost
4 dollars; the motor costs 129. Screws run through the layers of plastic, and a brass piece strengthens the shaft.

## What the measurements say

- The gear passes on about 90% of the energy it receives, in most conditions.
- After 60 hours of movement, the efficiency was stable. The play in the gear grew slowly with wear.
- Six actuators from two different printers behaved alike.
- An arm of five actuators returned to its target within a few millimetres (a standard deviation of 3.4 mm over 100 repetitions).

Read the 60 hours with their load. The arm lifted half a kilogram at half a metre. By Radar's calculation, holding that takes about 2.5 N·m, one eighth of the 20 N·m reached in the other tests. The authors
themselves ask for more study of the effect of heat on the plastic during long work.

The walking was learned in a simulator and moved to the robot without extra training. The scenes with the hands, writing and a Rubik's Cube, are different: a person guides the arms with two controllers.

## A lesson in how a robot stops

Radar read the control program of the walking legs. It has three levels:

1. a neural network decides the position of each joint, 25 times per second;
2. a messenger program sends the latest position to the motors, 250 times per second;
3. each motor has its own guard: after one second without a message, it leaves its order and only slows the movement.

The third level is a good design, since the motor protects itself even when the computer has stopped. Now suppose that only the first level stops. The messenger continues to send the last position, again and again.
For the motor, all is well. The authors saw the question: a note in their code asks to detect a delayed action.

Radar wrote a small model of these three levels in Haro, with two rules for the guard:

| what happens | guard fed by any message | guard fed by a new decision |
|---|---|---|
| the cable is cut | stops, after the chosen delay | stops, after 118 ms |
| the network freezes, the messenger continues | continues with the old order | stops, after 118 ms |
| one decision is missed | continues | continues |

The second rule asks for one thing: each decision carries a number. The guard counts a new number as life, and allows three periods of 40 ms. This is a model on a computer, made to compare the two rules.

## Why it matters to Softanza

- **For Harobanda**, which plans a brain and a body for machines, with a regular sign of life between them. This robot shows where the sign must come from: from the one who decides, and never from the one who carries the message.
- **For Zindara**, the course is already there: one actuator, about 190 dollars, teaches gears, motors and control. Berkeley uses it in a mechanical engineering class.
- **For every project that publishes plans**: the team keeps a dated list of corrections, such as a wrong housing file and two bearings exchanged in the list of parts. A builder reads it before printing.

## What it prepares for later

- **An order with its age.** Every order to a machine says which decision it comes from and how long it is valid.
- **A model with its settings inside.** Here the network is one file, and the order of the joints, the forces and the limits are in another. A request in the project asks to put both in one. With a wrong pair, the right
  network would move the wrong joint.

## What we do

The rule of the fresh order is sent to the desk that prepares Harobanda for small boards, with the two tests: a cut cable and a frozen brain.

If you wish to try, print one actuator first. Choose the robot afterwards.

## Sources

- [The paper](https://arxiv.org/abs/2504.17249)
- [The project's site](https://lite.berkeley-humanoid.org/)
- [The repository](https://github.com/HybridRobotics/berkeley-humanoid-lite)
- [The program that runs on the robot](https://github.com/HybridRobotics/berkeley-humanoid-lite-lowlevel)
- [The program inside each motor](https://github.com/T-K-233/Recoil-Motor-Controller-BESC)
