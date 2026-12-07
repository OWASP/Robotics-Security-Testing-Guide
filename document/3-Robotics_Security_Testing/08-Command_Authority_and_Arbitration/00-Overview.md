# Command Authority and Arbitration Overview

## Introduction

Many robots accept motion commands from more than one source. A single mobile robot may be driven by its navigation stack, an AI planner, a remote teleoperator, a local joystick, and a fleet management system. An industrial arm may take commands from its teach pendant, a cell PLC, and an external motion interface. Something must decide which of these sources is allowed to move the robot at any moment. That decision is **command authority**, and the component that makes it is the **arbitration layer**.

Arbitration is rarely a single, clearly documented component. It is often spread across a command multiplexer, a mode switch, controller configuration, and the behavior of each source when it stops sending. As a result, the rules that decide who controls the robot are often implicit, and they are tested less often than the individual sources.

The test cases in this section examine which source is in control, how control passes between sources, and what the robot does when a source fails, loses its link, or tries to act beyond its role.

## Where Testers Encounter It

- **Mobile robots and AMRs:** autonomous navigation runs by default; an operator can take over with a joystick or a remote teleoperation console; a fleet manager can pause, reroute, or dispatch the robot.
- **Industrial manipulators:** the teach pendant controls the arm in manual mode; a PLC or cell controller runs it in automatic mode; external interfaces let other software stream motion commands.
- **AI-driven robots:** a language model, vision-language-action model, or AI planner acts as one more command source alongside conventional controllers and human operators.
- **Remote operations:** operators control robots over Wi-Fi, cellular, or internet links, where latency, packet loss, and disconnection are normal operating conditions.
- **SDK and API clients:** platforms that expose a programming interface let third-party applications command motion, often alongside the vendor's own controller application.

## How Arbitration Works

### Command Sources

A command source is any component that can send motion commands to the robot. Each source has a role (for example, autonomy, operator, or maintenance) and usually a communication path that can fail independently of the others. Sources may have different permissions; arbitration priority alone does not establish trust or authorize a source to perform an action.

### Arbitration Mechanisms

Common designs include:

- **Priority multiplexers:** each input has a priority; the arbiter forwards commands from the highest-priority input that is currently active. On ROS 2, [twist_mux](https://github.com/ros-teleop/twist_mux) is a widely used example.
- **Mode switches:** a physical selector or software mode (for example, manual or automatic) decides which class of source is accepted.
- **Leases or tokens:** a client must acquire an explicit lease before it can command motion and must keep renewing it. When renewals stop, the lease expires and another client may be able to acquire it.
- **Exclusive resource claims:** in [ros2_control](https://control.ros.org/), a hardware command interface can be claimed by only one active controller at a time, so switching controllers also switches which software commands the joints.

### Liveness and Fail-Safe Behavior

Arbiters need to detect when the source in control has stopped communicating. They do this with liveness checks, such as input timeouts and heartbeat locks. Operators often hold an enabling (deadman) control that must stay pressed for motion to be allowed. Components closer to the actuators, such as motor controllers, often have their own downstream timeout that stops the robot when commands stop arriving.

How these mechanisms interact determines what happens at a transition. For example, when an operator's link drops, a priority multiplexer may stop forwarding the operator's commands and start forwarding commands from a lower-priority source that is still publishing, without any explicit handover.

## Why It Matters for Security

Command authority is the point where access to a system turns into the ability to move it.

- **Authority follows the communication path.** In many designs, any process that can send on a source's channel gains that source's authority. An attacker who can publish to the highest-priority input, acquire a lease, or switch a mode controls the robot.
- **Attackers can trigger transitions.** Jamming, Wi-Fi deauthentication, or flooding a link can force the "link lost" transition on demand. If that transition hands control to another source, or leaves the robot moving, the attacker controls when it happens.
- **Implicit rules hide unsafe states.** Fallback to a lower-priority source, locks without liveness checks, or zero timeouts can let a robot resume a stale task or keep moving with no source in control.
- **Safety assumptions depend on it.** Where the operating mode requires single point of control, motion commands from other sources must not affect the robot while the designated operator holds control. A weakness in arbitration can break that assumption even when each source behaves correctly.

Because arbitration sits between software that is commonly attacked and the actuators, weaknesses here have direct physical consequences. Tests in this section should follow Section 2.3 (Rules of Engagement and Kinetic Containment).

## Glossary

Terms used across the test cases in this section:

- A **command source** is any component that can send motion commands to the robot.
- An **arbitration layer** decides which command source is in control at any moment, such as a command multiplexer or a mode switch.
- A **transition** is any change affecting the source in control: a planned handover from one source to another, or an unplanned event such as losing the link to the source in control, whether or not another source then takes over.
- The **expected behavior** is what the target's specification says should happen at each transition.
- An **enabling control** (also called a deadman control) is a control the operator must hold for motion to be allowed; releasing it should stop motion.
- A **liveness check** detects that a source has stopped communicating, such as a timeout that triggers when no messages arrive.
- A **downstream timeout** is a timeout in a component closer to the actuators than the arbiter, such as a motor controller, that stops the robot when commands stop arriving.

## References

- twist_mux - https://github.com/ros-teleop/twist_mux
- ros2_control - https://control.ros.org/
- ISO 10218-1:2025, Robotics - Safety requirements - Part 1: Industrial robots (5.5.1 Single-point-of-control, 5.5.4 Enabling function)
- IEC 62745:2017, Safety of machinery - Requirements for cableless control systems of machinery
