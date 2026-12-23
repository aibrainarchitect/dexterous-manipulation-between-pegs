# Five-Fingered Dexterous Manipulation Between Conveyor Pegs

**Research objective · Collision-free loading and unloading of bowls and plates**

A five-fingered hand has to fit between the pegs twice. On the way in, the fingers need room to reach the rim. On the way out, the hand and the dish must clear the same opening together. A grasp that holds a bowl securely can still trap a finger behind a peg.

> [!NOTE]
> **Hardware trials · Reduced speed for safety**  
> We deliberately run the robot at reduced speed during current hardware trials. The observed motion does not represent the target operating speed.

## Video

[Watch the hardware trial · 29 s · MP4](media/trial.mp4)

The robot approaches the bowl and closes its fingers around the rim at reduced speed. The recording ends before transfer or extraction.

## The manipulation problem

In a flight-type dishwasher, rows of conveyor pegs support dishes during transport. For the robot, the critical constraint changes as soon as the hand takes the weight of a dish.

| Phase | Loading | Unloading |
| --- | --- | --- |
| Approach | Choose a grasp that leaves the insertion path open. | Find a path to the exposed rim without striking a peg. |
| Contact | Seat the dish against its supports before releasing it. | Establish opposing contacts while the dish is still supported. |
| Withdrawal | Open the fingers and retract without disturbing the dish. | Lift until the rim and fingertips clear the pegs, then translate. |

A plate offers little space beneath its edge. A bowl gives the fingers more surface to wrap around, but its curved wall can push the fingertips outward toward the pegs. Both cases require checking the full motion of each finger as the hand opens and closes.

## Approach under development

We are combining grasp configuration selection, collision-aware motion planning and residual reinforcement learning. The key question is whether a given grasp leaves a feasible path out of the peg array.

1. **Generate candidate grasps.** Each candidate pairs a wrist pose relative to the dish (the *grasp pose*) with joint angles for all five fingers. Together they define the *grasp configuration*. For a bowl, two grasps at the same rim location can differ in whether the thumb clears the nearest peg.
2. **Plan the full motion.** For unloading, check the approach, finger closure and extraction against the peg geometry. Once the fingers close, check the swept volume of the hand and dish together. For loading, include the space needed to open the fingers and withdraw after seating the dish.
3. **Select a reference motion.** The proposed planner filters candidates for clearance and aligns them with the moving pegs. A Transformer selects a reference motion online from the remaining candidates.
4. **Learn local corrections.** A residual policy learns adjustments to the selected motion during grasping and extraction. The training objective is to maintain the grasp as the dish clears the pegs while avoiding unintended contact.

### Simulation and training

We are sampling generated hand motions and augmenting simulated loading and unloading episodes for reinforcement learning. A generated hand motion achieved a pick-and-place with a patterned bowl. Extracting a dish from between moving pegs remains a separate validation task.

## Hardware and teleoperation

**Platform** · Galaxea R1 Pro · Wuji Hand 2 · Meta Quest · Isaac Sim

I worked on the teleoperation and hand-retargeting workflow for collecting manipulation demonstrations. Two issues stood out during hardware trials.

- **Wrist geometry.** The adapter increased the distance from the robot wrist to the fingertips. Small changes in wrist angle produced larger shifts at the rim, making the final approach difficult to control.
- **Retargeting latency.** Finger closure lagged behind operator motion. During extraction, the operator had to establish a secure grip in the narrow gap before initiating lift.

These observations motivate separate checks for wrist alignment and finger timing. A missed rim before closure and a slipping dish after lift call for different corrections.

## Hardware observations

| November 2026 trials | Observation |
| --- | --- |
| Five-finger loading | Loading was feasible under teleoperation. |
| Five-finger unloading | Reliable extraction remained an open problem. Retargeting delay complicated grasp timing. |
| Alternative end effectors | Three-finger trials exposed sensitivity to plate thickness and size. Two-finger trials provided a separate baseline. |

The trials establish feasibility for teleoperated loading. A collision-free success rate for the five-finger system has yet to be measured.

## Validation plan

1. **Establish a stationary baseline.** Run ten attempts per dish type and direction. Record first unintended contact, grasp stability, final placement and operator intervention.
2. **Measure clearance throughout the motion.** Track the closest finger–peg distance separately from dish–peg contact. Intended support contact during seating is part of the task.
3. **Evaluate motion selection and correction.** Compare reference-motion replay with a learned selector and residual reinforcement learning for local corrections near the pegs.
4. **Introduce conveyor motion.** Repeat at 10 and 17 mm/s. The short conveyor leaves little room for recovery. Score only the first attempt, without retries, and report success rate and cycle time separately for loading and unloading.
