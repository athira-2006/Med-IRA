# Med-IRA hospital assistant

Room 201

Room 202

Room 203

Room 204

Room 205

Reception

Nurse station

Pharmacy

Doctor’s cabin

Home station and dock

1\. Bottom chassis and sensors

2\. DC motors

3\. Wheel assembly

4\. Caster wheel

5\. Battery pack

6\. Motor driver and power board

7\. Medicine storage compartment

8\. Internal electronics mounting plate

9\. Main processing unit

10\. Communication module

11\. Robotic arms and servo motors

12\. Touchscreen display

13\. Microphone and speaker module

14\. Robot head and display

15\. Camera and vision sensor module

## Mission control

\
\
Camera: Drag to rotate, scroll or pinch to zoom.\
Patient replies I choose Timeout (s) 12

## Robot assembly

Select a component to see its purpose.

**How it connects.** The battery feeds the power distribution board, which supplies the motor driver and, through voltage regulators, the computer and servos. The computer reads the camera, range sensors and microphone, drives the screen, speaker and communication module, and sends speed commands to the motor driver. The driver powers the two DC motors, which turn the wheels; the caster only supports.

All 3D parts are conceptual. No hardware has been selected yet.

## Evaluation scenarios

\
[ ] Repeat patrol continuously

## Robot state

HOME CHARGING BUSY LOW BATTERY

---

IDLE AT HOME NAVIGATING PATIENT PATROL PATIENT INTERACTION MEDICINE DELIVERY RETURNING HOME CHARGING OBSTACLE DETECTED COLLISION DETECTED STUCK MANUAL RECOVERY

## Robot touchscreen

Hello! I am Med-IRA. How can I help?

---

Patient request from Room 201 

## Dashboard

| Location | **Home station** |
| --- | --- |
| Activity | **Idle** |
| Destination | **–** |
| Navigation | **Ready** |
| Emergency | **Clear** |
| Battery | **100%** |
| Charging | **Full, on dock** |
| Dock link | **Connected** |
| Error | **None** |
| Simulated time | **9:24** |

## Alerts at nurse station

None

## Patrol and medicine (all simulated)

| Room | Patrol | Medicine | Delivery |
| --- | --- | --- | --- |
| 201 | Not checked | Medicine A, 9:00 | Pending |
| 202 | Not checked | Medicine B, 9:15 | Pending |
| 203 | Not checked | Medicine C, 9:30 | Pending |
| 204 | Not checked | Medicine D, 9:45 | Pending |
| 205 | Not checked | Medicine E, 10:00 | Pending |