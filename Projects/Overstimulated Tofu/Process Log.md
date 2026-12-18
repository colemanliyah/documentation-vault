# Process Log — Overstimulated Tofu

(newest first)

Sources: [Curious Cube (Notion)](https://app.notion.com/p/Curious-Cube-2fd08153eea380f5b0dbd1a3d21a8814) · [Final – Curious Cube Continuation (Notion)](https://app.notion.com/p/Final-Curious-Cube-Continuation-33e08153eea380f0849cc2e21d122bf9). Photos and videos stay in Notion. Finished project photos are in `attachments/` and shown in the [[README]].

---

## Cut from the portfolio page
Text taken off the Google Site to keep it short. Kept here for reference.

**Concept statement (original conclusion):**
Overstimulated Tofu was a slow technology that explored how interaction carries consequence by inviting users to engage with a responsive bio-based object that physically deforms over time. Through a feedback loop of sensing and actuation, the system translates curiosity-driven input into visible "cost," shifting the user's relationship from exploration to care and restraint. Working with biomaterials as my practice, I use their malleability and responsiveness to embody this tension between interaction and consequence. The cube had three behavioral states, gradually becoming overstimulated over time.

**Original overview description:**
A responsive biomaterial cube that turns human consumption into a visible consequence. As viewers approach, the cube's breathing mechanism shifts and deforms, revealing how observation and overconsumption can overwhelm a living system.

---

## Final continuation: extending to three cubes
**What I did:**
Planned to extend the project to three tofu cubes, each with a different intangible sensor representing overstimulation. The mechanism inside stays the same for all of them: a push against the walls. Each cube senses the body without touch, and as stimuli accumulate the mechanism expands outward.

Sensor mock-ups:
- **Light** (visual overstimulation): photoresistors
- **Heat** (accumulated presence): thermometers, infrared thermometer. A slow interaction.
- **Proximity, touch** (invasion of space): capacitive
- **Proximity** (invasion of space): IR beam
- **Proximity, too many people**: ultrasonic or IR sensor

Questions I brought for feedback: have you worked with these sensors, would they be intuitive to interact with, does the overstimulation message come through, and where would it go (defaulting to practicality)?

**Fabricating the scissor mechanism: it wasn't working.**
I kept trying to scale down a premade file to fit, and it kept throwing off the tolerances and holes. I didn't have enough of a conceptual understanding to make one from scratch, so I pivoted to a similar mechanism I could prototype and understand faster.

- **Rack and pinion:** tried cardboard and laser-cut versions (reference: Hyunjoo Oh's Up-Down + Rack and Pinion) and gear-based 3D files. Problem: the box is 4.2 cm tall, so the whole system would need to scale down to that height. Gears and racks need very constrained space, which made them ineffective here.
- **Sliding mechanism:** explored next.

**Conceptual pivot:**
The project explores how interaction carries consequence: a responsive bio-based object that physically deforms over time, turning curiosity-driven input into visible "cost" and shifting the user from exploration to care and restraint.
Not all interactions have a cost. Unconscious or excessive interaction does. The piece is about making someone realize they crossed a line and are now responsible for harm.
Direction from this: proximity may be the best sensor; keep the form a cube but soften it; behavior should accumulate into slow damage.

**Open questions:**
- Is a silicone cube mold the right form factor, or does it feel too neutral and geometric?
- Which sensor best communicates the narrative: light (heat/light metaphor) or proximity (curiosity, hesitation)?

**Considerations:** three motion behaviors to carry the narrative: slow move in then pop out, stretching the sides a lot, and gradual collapsing.

**For the open call:**
- Between the lines: how can an interface communicate consequence without language, so users infer their own impact through subtle material and behavioral changes?
- Placement: semi-dark space, window or corner installation, media arts lab, table-height object, pedestal.
- Behavior: time-based deformation.

---

## Curious Cube: original build
Just like us, every living organism gets overstimulated. We set out to make a biomaterial cube from an agar agar biocomposite that senses human proximity with an IR distance sensor and responds with a servo-driven breathing mechanism that contracts as you approach, like a living organism reacting to an overstimulating environment.

### Kinetics
My first idea was a moving mechanism inside the box: a motor with offset weights.
- **Feedback:** there likely wouldn't be enough force to move the box. Try a solenoid or an active gyroscope.
- An active gyroscope seemed too heavy, and braking the spinning wheel would be hard. Vibration motors kept coming back.
- **Feedback:** use traditional ways of making motion instead of recreating them. Focus on enclosing and hiding an existing mechanism.

Prototype ideas:
1. Weights on the four corners of the box, to see if some combination moves it even a little
2. A solenoid
3. Existing rotation and linear-movement mechanisms hidden under the box
4. A ball bearing controlled by a sensor or motor, then covered

Considerations: the box material (biomaterials), friction, and whether components can be enclosed. Plates would have to be the cube walls, which might not fit the biomaterials goal.

### Pivot to moving walls
Options: linear actuators (rack and pinion), scissor linear actuators, a wedge between the walls.
We chose the simple linear actuator and the scissor mechanism. The linear actuator was less ideal because it needed a rigid body to hold the weight in place, and enclosing all of it was harder than the scissor mechanism would be if it worked.

### Prototyping
- **Approach 1:** 3D printed a linear actuator. Printing gear mechanisms is hard, especially from someone else's files, and the linear part got stuck. A 3D-printed scissor mechanism attached to a servo did work. Takeaway: the spaces are tiny, so the print has to be very accurate.
- **Approach 2:** pivoted fully to a scissor linear actuator, 3D printed and assembled with M3 nuts and screws. Friction made it behave inconsistently. Fix: reprinted on better printers and added washers between the joints, which helped a lot.
- Plan: attach both sides of the mechanism to rigid walls tucked inside the biomaterial box.

Test code (servo sweep):
```cpp
#include "Servo.h"
Servo servoMotor;
int servoPin = 9;
void setup() {
  Serial.begin(9600);
  servoMotor.attach(servoPin);
}
void loop() {
  servoMotor.write(0);   Serial.println("Servo at 0 degrees");   delay(3000);
  servoMotor.write(90);  Serial.println("Servo at 90 degrees");  delay(3000);
  servoMotor.write(180); Serial.println("Servo at 180 degrees"); delay(3000);
  servoMotor.write(90);  Serial.println("Servo back at 90 degrees"); delay(3000);
}
```

### Biomaterials
Goal: an agar agar biocomposite cube. Recipes and results are in the [[README#Making the Bioplastic]]. Extra notes from Notion:
- **Approach 1:** the objective was a sheet thick and rigid enough to hold a cast box, not just decorate one.
- **Approach 2:** the bottom was exposed while air drying, which likely pulled on the walls and cracked the bottom. Next time: slow the drying for the first 24 hours, then demold and keep air drying.
- **Approach 3:** wood flour would also have made the texture too rigid. Uneven drying causes warping.
- **Approach 4:** went back to the basic recipe because fillers were giving me trouble. A partly wet cube works because the walls are flimsy without tearing. Control drying by bagging it (humidity) and keeping it in the fridge.
- **Approach 5:** we got lucky: the right balance of flexible and sturdy.

What I learned:

| Material type | Effect |
|---|---|
| Fibers (gauze) | stop cracks, allow flexible structures |
| Particle fillers | increase rigidity and dimensional stability |

| Solid mass % | Effect |
|---|---|
| 0–10% | loose structure, prone to shrinking |
| 10–20% | flexible structure |
| 20–35% | rigid composite structure |

### Sewing
Sewed into the agar agar box and the MCC material. Agar agar tore more easily, so MCC was the better option. MCC with gauze stayed very flexible after days of drying and didn't warp much. Cardboard holds the mechanism better than a paper plate; more rigid plates may be needed.

### Final casting
- Ordered a silicone mold big enough for the mechanism. Options were limited and made a rectangular box rather than a cube.
- Didn't like it: the scale and gem shape told a different story. Got a new mold, and realized we didn't want to give up on an actual cube.
- The problem: a mechanism we'd spent a long time perfecting was too big for the molds we wanted, and the molds that fit it didn't fit the vision.
- Solution (which we tried hard to avoid): 3D print a scaled-down mechanism. Meanwhile I cast at our ideal cube size.
- Earlier strips were warping, so I kept the cube mold in the fridge to slow drying and control its lifespan.

### 3D modeling & printing
- Scaling isn't just dragging a corner (lesson from Intro to Fab). The servo hole was fixed, so the legs couldn't change much without going out of proportion. The only way forward was a smaller servo: an SG90.
- It worked. I designed M3 holes but M3 screws didn't fit, so we used M2 screws and washers, which were loose. A hole slightly smaller than M2 would give a press fit.
- Tested that the servo had enough torque to rotate the mechanism. Breakthrough.

### Putting it all together
- The small motor wasn't strong enough to push the walls; it had no torque against even small forces. It was very hard to get a smooth scissor mechanism that fit inside the cube and was strong enough to move the walls. (We didn't document this part.)
- Peers pointed out that only the servo head coming out and a stable servo matter; the servo doesn't need a snug pocket. That let us use the small mechanism with the large servo.
- Redesign: iterated on several servo + mechanism prototypes. Using a screw to connect to the servo head added height and barely fit the mold, so we sanded the connection to take a proper servo head. Still a bit tall, so I added height to the lid with superglue and scrap pieces.
- Test: cut a hole in the mold for the LiDAR sensor. Coded an idle breathing motion, light pulses against the walls, a small expansion when someone approaches and contraction when they leave.
- Carved the "eyes" hole with a utility knife. Very tricky because the material is so sensitive.
- Made a backup mold and set up the final one for the presentation.

### Putting it all together (actually this time)
Took everything off the breadboard and powered it with four 1.5 V alkaline batteries.

### Final documentation
Logo by Beverly. Final description: a biomaterial cube that senses human proximity with an IR distance sensor and responds with a servo-driven breathing mechanism that contracts as you approach, simulating a living organism reacting to an overstimulated environment. User testing photos and quotes are in the [[README#Playtesting + Reactions]].

**Next steps (from Notion):**
- See Beverly's blog for our version of adding optic fibers (Week 7, Midterms).
- For the final: make 3–5 overstimulated cubes, each with a different intangible sensor.
