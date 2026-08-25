# Shop Floor

Forty-nine interactive lessons on what makes an employable robotics engineer — the physics, the
geometry, the control theory, the sensing, the software and the mechanical craft underneath it all.

Every panel is a live simulation you can break, not a diagram of one. Nineteen of them are
interactive 3D scenes you can orbit, zoom and drag.

**[Open the live version →](https://USERNAME.github.io/REPO/)**

One HTML file. No build step. Open `index.html` in a browser and it works.

## The curriculum

**Stage one — the physics you can feel** (13 lessons)
Motion · Force · Rotation · Orientation. The derivative chain, `F = ma`, torque and moment of
inertia, `τ = Iα`, gimbal lock you can drive into and get stuck in, quaternions without the algebra,
and the `q`/`−q` interpolation bug.

**Stage two — where things are** (8 lessons)
Frames · Kinematics. World versus body frame, chaining transforms down a robot, joints and degrees
of freedom, forward kinematics, inverse kinematics with elbow-up/elbow-down and unreachable targets,
the Jacobian with a live manipulability ellipse, and singularities.

**Stage three — making it behave** (15 lessons)
Control · Sensors · Navigation. Open versus closed loop, P, D, overshoot and damping,
`kd = 2√(kp·m)`, integral action and windup; encoder quantisation, a complementary filter on a
noisy IMU, a real raycast lidar in a 3D room, pinhole projection and scale ambiguity; occupancy-grid
mapping, A* with a heuristic-weight slider, pure pursuit, and potential fields with the local-minimum
trap you can walk into.

**Stage four — building the real thing** (13 lessons)
Robot description · ROS 2 · Mechanical · Simulation. URDF with live-generated XML, joint types and
limits, visual versus collision versus inertial geometry; the node/topic graph with kill switches,
the `map → odom → base_link` chain and what a correction does to it, topics versus services versus
actions, and a QoS mismatch simulator; gear ratios and reflected inertia, motor torque-speed curves,
backlash and compliance, actuator sizing; timestep stability, and the sim-to-real gap with domain
randomisation.

## The idea

Channel colours stay constant across all forty-nine panels — blue is always position, amber is
always velocity, crimson always acceleration or force, green always the derivative above that, grey
dashed always the target. By stage two you read the derivative chain by colour without checking the
axis labels, which is most of the skill.

Each lesson opens with one sentence, gives you a numbered **Try this** list before it explains
anything, and closes with the jargon and why the topic comes up in interviews.

## Running it

Any static host, or open the file directly — there's no server requirement.

The 3D panels load three.js r128 from cdnjs. If that domain is unreachable, those panels show a
clear message and everything else still works. To run fully offline, download `three.min.js` next to
`index.html` and change the one `<script src=…>` tag in the head. The fonts come from Google Fonts
and degrade to system fonts if unavailable.

## Licence

MIT. Do what you like with it.
