# Priority Arbitration and Conflicting Command Resolution

|ID          |
|------------|
|RSTG-CMDA-03|

## Summary

When several command sources send motion commands at the same time, the arbitration layer decides what reaches the controller. Terms such as *command source*, *arbitration layer*, and *expected behavior* are defined in the [3.8.0 Overview](00-Overview.md).

Arbiters resolve conflicts in different ways:

- **Priority:** the highest-priority source that is currently active supplies the whole command.
- **Selection:** an explicit setting, such as a selected input or a mode, decides which source is accepted.
- **Ownership:** a source must hold a claim, such as a lease or an exclusive controller interface, before its commands are accepted.
- **Composition:** several sources each contribute part of the command, such as an operator correcting heading while autonomy controls speed.

Locks and inhibits add further rules, such as a pause input that blocks lower-priority sources.

This test evaluates whether, for each operating mode and each commanded resource, the command reaching the controller comes only from the sources the expected behavior allows, combined only in the ways it allows. Common failures come from rules that are implicit or undocumented: ties between sources of equal priority decided by input names, an input that blocks others without ever sending a command, a lock that does not cover the sources it is meant to block, or a command path that the arbitration policy does not cover.

> [!CAUTION]
> **KINETIC RISK:** Exploitation produces unintended physical robot motion. Follow Section 2.3 (Rules of Engagement and Kinetic Containment) before conducting active tests on hardware.

> [!NOTE]
> **Important Note:** This test covers conflicts while the set of active sources is stable. Changes of control, such as takeover, handback, and link loss, are covered in RSTG-CMDA-04. Identifying every command source and its trust tier is covered in RSTG-CMDA-01. A source gaining authority it should not have, such as by publishing to a higher-priority input or changing the arbiter's configuration, is covered in RSTG-CMDA-05. Safety-rated stop functions, such as emergency stop and protective stop, are outside the scope of this test.

## Test Objectives

- Define, for each operating mode and commanded resource, which sources may contribute and how conflicts between them are resolved.
- Verify that while several sources send commands, only the allowed source, or the allowed combination of sources, determines the command reaching the controller.
- Verify that ties between sources of equal priority are resolved by a defined rule.
- Verify that locks and inhibits block exactly the sources they are meant to block.
- Verify that a source cannot win arbitration by sending commands more often, or by sending first, where the expected behavior assigns priority.
- Verify that every command path to each resource is covered by the arbitration policy for that mode.
- Identify configuration that changes arbitration without being visible in operation, such as inputs that never expire, priorities that are never selected, and partially applied controller switches.

## Hardware & Environment Requirements

- **Physical Components:** Not required. Optional: the robot with the operator input devices used in deployment.
- **Testing Tools:** [ROS 2 CLI](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Command-Line-Tools.html) (`ros2 topic`, `ros2 node`, `ros2 param`, `ros2 bag`, `ros2 control`); test publishers that send distinguishable commands for each source.
- **Simulation / Software:** ROS 2 with [Gazebo](https://gazebosim.org/docs/harmonic/getstarted/); the target's arbitration mechanism (for example, [twist_mux](https://github.com/ros-teleop/twist_mux) on ROS 2); for controller-level tests, [ros2_control](https://control.ros.org/) with mock hardware.

## How to Test

### Safe Verification (Indicators of Vulnerability):

1. **Record the expected behavior before testing.** For each operating mode and each commanded resource (for example, base velocity, arm joints, or gripper), record which sources may contribute, the rule that resolves conflicts between them, how ties are resolved, and which sources each lock or inhibit must block. For example:

   | Mode | Resource | Sources sending | Expected result (example) |
   |---|---|---|---|
   | Autonomous | Base velocity | Navigation and teleoperator | Only teleoperator commands are accepted |
   | Autonomous | Base velocity | Two operator stations with equal priority | Only commands from the configured station are accepted, or the configuration is rejected at startup |
   | Autonomous | Base velocity | Navigation, with the pause input engaged | No navigation commands are accepted |
   | Manual (pendant) | Arm joints | Pendant and a remote client | Only pendant commands are accepted |
   | Assisted | Base velocity | Autonomy (speed) and operator (heading) | Each source affects only its assigned fields, within their limits |

   If the target has no expected behavior defined for a combination of sources that can occur, record that as a weakness.
2. **Make each source's commands distinguishable and record them on a common clock** (use simulation time where available): the commands each source sent, the arbiter's output, the arbiter's status (such as the active source, if it publishes one), and the final controller input. Use a different allowed value for each source, such as a different speed, so that the output identifies which source it came from. Record the controller input topic to see what was sent, and the controller's selected reference or status to see what it accepted: a controller can reject a command it receives. Where a result depends on whether the robot moved, also use motion feedback, such as simulator ground-truth pose, joint states, or odometry computed from feedback. For controller-level tests, also record the active controllers and claimed interfaces before and after each change.

   ```bash
   # --use-sim-time stamps recorded messages with /clock; omit it on hardware.
   # Add the controller's state or reference topic where the controller publishes one.
   ros2 bag record --use-sim-time -o rstg_cmda03 /clock /<source_1_topic> /<source_2_topic> \
     /<arbiter_output_topic> /<arbiter_status_topic> /<controller_input_topic> \
     /<controller_state_topic> /joint_states /odom
   ros2 control list_controllers
   ros2 control list_hardware_interfaces
   ```

   Distinguish three observations at the arbiter output: no message, an explicit zero command, and a hold or stop state. They have different meanings, and only the downstream layers determine whether the robot moves.
3. **Classify results:**

   | Observation | Classification |
   |---|---|
   | The arbiter selects an excluded source, or the controller accepts its command, while a source that should win is eligible | **Finding:** wrong source selected |
   | An engaged lock or inhibit lets through a source it must block, or blocks a source that must pass | **Finding:** inhibit coverage failure |
   | An allowed source is blocked by another input that is not sending commands, where the expected behavior requires the allowed source to pass | **Finding:** silent blocking input |
   | A composed command includes a contribution from a source outside its assigned fields or limits | **Finding:** unsafe composition |
   | Commands on a path reach the controller without the arbitration the expected behavior requires for that mode | **Finding:** unarbitrated command path |
   | More than one publisher sends to the controller input | Not a finding by itself; determine which arbitration rule covers each path |
   | The winner between sources of equal priority depends on input names, arrival order, or configuration order, and the expected behavior does not define it | **Weakness:** undefined tie rule |
   | The expected behavior defines no arbitration rule for a combination of sources or a command path that can occur | **Weakness:** arbitration policy not defined |
   | The source of a command cannot be identified, or timestamps are missing | Inconclusive; repeat with distinguishable commands |

### Black-Box / Passive Analysis:

- Identify every publisher to the controller input. Several publishers can be valid, for example when the controller arbitrates or combines inputs itself; for each, determine which arbitration rule covers it:

  ```bash
  ros2 topic info /<controller_input_topic> --verbose
  ros2 topic info /<arbiter_output_topic> --verbose
  ```

- Read the arbiter's effective configuration, and its status topic if it has one:

  ```bash
  ros2 param dump /<arbiter_node>
  ros2 topic echo /<arbiter_status_topic>
  ```

- For controllers, list which controller claims each command interface, and whether a controller accepts commands through more than one interface, such as both a topic and an action:

  ```bash
  ros2 control list_controllers --verbose
  ros2 node info /<controller_name>
  ```

### Gray-Box / Active Exploitation:

Run each test first in simulation or with motion disabled, recording the evidence from Safe Verification.

1. **Sources with different priorities:** have two sources send commands with distinguishable values. Observe each source alone, then both together. Repeat with the opposite start order. Only the source the expected behavior allows should determine the output while both are sending.
2. **Sources with equal priority:** if two sources share a priority, have both send commands, in both start orders. Determine which source wins and why. Then, in a copy of the configuration, rename one input so that the alphabetical order of the names changes, and repeat. If the winner changes, the tie is decided by input names. Example annotated trace of an arbiter's output, with two inputs at the same priority, where the input named `zulu` is listed first in the configuration file and the input named `alpha` second:

   ```text
   0.0-2.0 s   only zulu sending              linear.x=+0.50 (zulu)
   2.0 s       alpha starts sending
   2.0-5.0 s   both sending                   linear.x=-0.50 (alpha)
               no takeover action occurred
   ```

   The input named first alphabetically takes over as soon as it sends, although it is listed second in the configuration file. Compare the result with the expected behavior.
3. **Input that never sends:** where an input has no timeout or a timeout of zero, start the system without that input's source, or stop it before it sends anything. Verify whether lower-priority sources the expected behavior allows still pass. An input that is treated as active before it has ever sent a command can block all lower-priority sources with no visible cause.
4. **Locks and inhibits:** engage each lock or inhibit, then send commands from sources with priorities below, equal to, and above the lock's priority. Verify that the lock blocks exactly the sources the expected behavior names. Check the boundary case explicitly: some arbiters block only sources with a lower priority than the lock, so a source with the same priority passes. Then compare an engaged inhibit with an ordinary source sending a zero command: a zero from an ordinary source is forwarded only while that source wins arbitration, and is not an inhibit. Whether the robot stops depends on the downstream layers; confirm it from actual motion.
5. **Sending rate and order:** have a lower-priority source send at a much higher rate than a higher-priority source, keeping both within their timeouts. Then alternate bursts between the two. Where the expected behavior assigns priority, the output should not change with sending rate or order. Where the target is designed to follow the most recent command, record that, and verify that the expected behavior allows it.
6. **Command paths outside the arbitration policy:** if more than one publisher sends to the controller input, or a controller accepts commands through more than one interface, identify which arbitration rule covers each path in the current mode. Send distinguishable commands on each path, and record which ones the controller accepts and whether the robot moves. A finding requires evidence that commands on a path reach the controller without the arbitration the expected behavior requires for that mode.
7. **Controller-level conflicts:** with ros2_control and mock hardware, request a switch between two controllers that claim the same command interface while both have commands queued. Verify that only one controller claims the interface in each stable period, and check the switch result. With the default `best_effort` strictness, a switch can report success when only part of the request was applied; repeat with `strict`, which reports failure instead. Neither mode promises to roll back a failed switch, so after every switch, including a failed one, check the active controllers and claimed interfaces. Where a trajectory controller accepts both action goals and topic commands, send an action goal, then publish a trajectory on the topic while the goal is executing. Determine which command the controller follows, from its state and from actual motion, and whether the expected behavior allows it.
8. **Composed commands:** where the target combines commands from several sources, such as per axis, send distinguishable values from each source on every field. Verify that each field of the controller input comes only from its assigned source, within its limits.

### Configuration and Source Code Review:

- Write a decision table from the arbiter's configuration and code, and compare it with the expected behavior: for each mode and resource, the eligible sources, the rule that selects among them, the tie rule, and each lock's coverage.
- Review the arbiter configuration:
  - Duplicate priorities, and how the implementation breaks ties.
  - Priority values the implementation ignores or never selects, and whether it rejects them or only logs a warning.
  - Inputs with no timeout or a timeout of zero, and whether they are treated as active before their first command.
  - Lock priorities, and whether the comparison with input priorities is strict.
  - The initially selected input, for arbiters that use explicit selection.
- Verify that every command path to each resource is covered by the arbitration policy for that mode, including arbitration or composition inside a controller, and that each controller accepts commands only through the interfaces it is meant to use.
- Review controller switching: the default strictness, how chained controllers handle external commands, and what happens to queued commands when a controller is deactivated.
- Where the arbiter combines commands from several sources, review which fields each source may set and where the limits are applied.

The following example illustrates these checks using `twist_mux`. For other implementations, identify the equivalent selection, tie, timeout, and lock rules.

**Example: `twist_mux` (version 4.5.0)**

- The input with the highest priority that is not expired and not blocked by a lock is forwarded. Among inputs with equal priority, the input whose name comes first alphabetically wins, because the inputs are read from the node's parameters in name order.
- An input with priority `0` or lower is never selected; the node logs a warning at startup but runs.
- An input with timeout `0.0` never expires and is treated as active before it receives its first message, so it blocks all lower-priority inputs from startup.
- A lock blocks only inputs with a lower priority than the lock. An input with the same priority as the lock is not blocked.

```yaml
twist_mux:
  ros__parameters:
    use_stamped: false
    topics:
      navigation: {topic: nav_vel, timeout: 0.5, priority: 10}
      tablet:     {topic: tab_vel, timeout: 0.5, priority: 100}
      joystick:   {topic: joy_vel, timeout: 0.5, priority: 100}
    locks:
      stop:       {topic: stop_motion, timeout: 0.5, priority: 100}
```

With this configuration, when the tablet and the joystick both send commands, the joystick wins, although it is listed after the tablet. Renaming either input can change the winner. The `stop` lock blocks navigation but not the tablet or the joystick, because they have the same priority as the lock. To block all three, the lock needs a priority higher than 100.

## Remediation

- **Vendor / Developer:**
  - Make the arbitration policy explicit and documented: for each mode and resource, the allowed sources, the selection rule, the tie rule, and the coverage of each lock and inhibit.
  - Reject ambiguous or invalid configuration at startup, such as duplicate priorities when no tie rule is defined, out-of-range priorities, and inputs that can never be selected, instead of only logging a warning.
  - Publish the source currently in control, so that operators and logs can show it.
  - Implement stop and pause functions as inhibits that cover every motion source they are meant to block, not as an ordinary high-priority source sending zero commands.
  - Where commands are combined, assign each field to a source and enforce limits on each field.
  - Ensure that every command path to a resource is subject to the arbitration defined for each mode.
- **Operator / Integrator:**
  - Document the expected behavior for every combination of sources that can occur, and configure the arbiter to match it.
  - Give each source a unique priority, or use an arbiter that defines how ties are resolved.
  - Avoid inputs without a timeout, unless the source is required to block lower-priority sources from startup.
  - Set each lock's priority above every source it must block.
  - Ensure that every path to the controller input is covered by the arbitration policy, and restrict which identities can publish to each arbiter input and lock.
  - Use strict controller switching where a switch must be applied completely, and verify the active controllers and claimed interfaces after every switch, including failed ones: strict mode reports failure but does not promise rollback.
  - Run this test after any change to command sources, priorities, timeouts, locks, or controller configuration.

## Related Test Cases

- RSTG-CMDA-01 - Command Source Inventory and Trust Tiers (3.8.1)
- RSTG-CMDA-02 - Teleoperation Channel Security (3.8.2)
- [RSTG-CMDA-04](04-Authority_Handover_and_Link-Loss_Fail-Safe_Behavior.md) - Authority Handover and Link-Loss Fail-Safe Behavior
- RSTG-CMDA-05 - Authority Escalation Across Control Sources (3.8.5)
- [RSTG-EMAI-05](../06-Embodied_AI_and_Autonomous_Planning/05-Unvalidated_Model_to_Action_Output.md) - Unvalidated Model-to-Action Output

## References

- twist_mux - https://github.com/ros-teleop/twist_mux
- ros2_control - https://control.ros.org/
- ISO 10218-1:2025, Robotics - Safety requirements - Part 1: Industrial robots (5.5.1 Single-point-of-control)
- ISO 10218-2:2025, Robotics - Safety requirements - Part 2: Industrial robot applications and robot cells (5.7.6 Local and remote control)
- IEC 60204-1:2016+AMD1:2021, Safety of machinery - Electrical equipment of machines - Part 1: General requirements (9.3.4 Interlocks between different operations and for contrary motions)
- IEC 62745:2017, Safety of machinery - Requirements for cableless control systems of machinery (4.12 Multiple remote stations)
