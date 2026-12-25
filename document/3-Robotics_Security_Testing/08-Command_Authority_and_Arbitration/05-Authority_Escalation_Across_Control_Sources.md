# Authority Escalation Across Control Sources

|ID          |
|------------|
|RSTG-CMDA-05|

## Summary

Each command source has a trust tier: the operations it may perform, on which resources, in which operating modes. Authority escalation occurs when a source, or anyone able to act as it, makes a control decision its tier excludes. Terms such as *command source*, *arbitration layer*, and *expected behavior* are defined in the [3.8.0 Overview](00-Overview.md).

Escalation does not require a new identity or a higher priority. A source can exceed its tier by:

- **Acting as another source:** sending on an input, lock, or selector reserved for a different source.
- **Displacing another source's work:** replacing or cancelling a goal or task that another source owns.
- **Reassigning control:** switching or loading controllers, changing lifecycle states, or selecting a different mode or control station.
- **Removing a constraint:** disabling an enabling requirement, a limit, or a software monitor that applies to its own commands.

This test evaluates both prevention and detection. For each decision a source's tier excludes, it checks whether the target rejects the decision, and whether the target records it and informs the affected source and operator. Common causes include authority that follows the communication path rather than the identity, servers that accept goals and cancellations from any client, a second command interface that overrides the first, services that reassign control without checking the caller, and gateways that make every user appear as the same identity.

> [!CAUTION]
> **KINETIC RISK:** Exploitation produces unintended physical robot motion. Follow Section 2.3 (Rules of Engagement and Kinetic Containment) before conducting active tests on hardware.

> [!NOTE]
> **Important Note:** This test starts from the command source inventory and trust tiers established in RSTG-CMDA-01, and tests whether a source can make decisions beyond them. Which source wins while the set of active sources is stable is covered in RSTG-CMDA-03, and planned and unplanned changes of control in RSTG-CMDA-04. Obtaining another source's credentials, and attacks on a channel such as spoofing, replay, or bypassing middleware security, are covered in Section 3.3, RSTG-APPL-02, and RSTG-CMDA-02. Validation of AI model output is covered in RSTG-EMAI-05. Safety-rated stop functions are outside the scope of this test.

## Test Objectives

- Identify, for each trust tier, the control decisions it excludes: selecting a source, owning or replacing active work, assigning controllers, changing lifecycle states, removing constraints, and selecting modes or control stations.
- Verify that a source cannot act on an input, lock, or selector reserved for another source.
- Verify that a source cannot replace or cancel work owned by another source unless the expected behavior allows it.
- Verify that only the roles allowed to do so can switch controllers, change lifecycle states, or change the operating mode or control station.
- Verify that a source cannot remove an enabling requirement, limit, or monitor that applies to it.
- Verify that prohibited attempts are recorded, and that a displaced source and the operator are informed, where the target requires it.

## Hardware & Environment Requirements

- **Physical Components:** Not required. Optional: the robot with its operator devices and mode selector, to confirm interfaces outside the middleware.
- **Testing Tools:** [ROS 2 CLI](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Command-Line-Tools.html) (`ros2 topic`, `ros2 action`, `ros2 service`, `ros2 param`, `ros2 lifecycle`, `ros2 bag`, `ros2 control`); test clients that run as separate identities and send distinguishable commands and goals.
- **Simulation / Software:** ROS 2 with [Gazebo](https://gazebosim.org/docs/harmonic/getstarted/); for controller-level tests, [ros2_control](https://control.ros.org/) with mock hardware; the target's middleware security files and gateway configuration.

## How to Test

### Safe Verification (Indicators of Vulnerability):

1. **Record the protected decisions before testing.** Start from the RSTG-CMDA-01 inventory and trust tiers. For each operating mode, record which roles may make each control decision, and what the target must record or report when a decision is rejected. For example:

   | Decision | Mode | Allowed roles (example) | Expected result for other roles (example) |
   |---|---|---|---|
   | Send a trajectory goal for the arm | Automatic | Cell controller | Rejected and logged |
   | Cancel or replace the active arm goal | Automatic | The goal's owner, the cell controller | Rejected; owner's goal continues |
   | Switch arm controllers | Maintenance | Integrator | Rejected and logged |
   | Disable the joystick's enabling requirement | Any | Integrator, at configuration time only | Rejected at runtime |
   | Select remote control | Manual | Local operator at the pendant | Rejected; local operator keeps control |

   If the target does not define who may replace, cancel, or reassign control, or what must be recorded, record that as a weakness.
2. **Collect evidence for each attempt, with timestamps on a common clock** (use simulation time where available): the requesting identity, the request, the decision and its reason, the resulting authority (selected source, goal owner, active controller, or effective setting), the controller input and actual motion, the result or status reported to each affected source, and any log entry or alert.

   ```bash
   # --use-sim-time stamps recorded messages with /clock; omit it on hardware.
   ros2 bag record --use-sim-time -o rstg_cmda05 /clock /<motion_topic> \
     /<action_name>/_action/status /<action_name>/_action/feedback \
     /<controller_input_topic> /joint_states /odom
   ros2 control list_controllers
   ```

   Record each source's action result as well as the robot's state: a source can receive a result that does not match what was executed.
3. **Classify results:**

   | Observation | Classification |
   |---|---|
   | An identity makes a control decision its tier excludes, such as replacing or cancelling another source's goal, selecting a source, switching a controller, or changing the mode | **Finding:** authority escalation |
   | An identity removes an enabling requirement, limit, or monitor that applies to it, and the change takes effect | **Finding:** constraint removed by the constrained source |
   | A source's work is replaced or cancelled and the source receives a success result, or no result, where the expected behavior requires it to be informed | **Finding:** displacement not reported |
   | A prohibited attempt, accepted or rejected, is not recorded where the target requires it | **Finding:** escalation not detected |
   | A source replaces its own work, or another role does so under an allowed delegation | Not a finding |
   | The target defines no rule for who may replace, cancel, or reassign control, or no recording requirement | **Weakness:** escalation policy not defined |
   | The requesting identity cannot be attributed, for example behind a shared gateway, or a rejection was caused by a functional error rather than an authorization decision | Inconclusive; record the missing evidence |

### Black-Box / Passive Analysis:

- List the action servers that control motion, and the clients of each:

  ```bash
  ros2 action list -t
  ros2 action info /<action_name>
  ```

  The standard ROS 2 action server callbacks receive the goal and its ID, but no authenticated identity of the client that sent it. Where only some clients may replace or cancel a goal, determine which layer enforces it: middleware permissions, a gateway, or identity data carried in the request and checked by the server.
- List the services that reassign control, such as controller switching and loading, lifecycle transitions, input selection, and monitor toggles, and determine which identities can call each one:

  ```bash
  ros2 service list -t | grep -E 'switch_controller|load_controller|change_state|select|toggle'
  ```

- Identify resources that accept commands through more than one interface, such as a controller with both an action and a topic. A command on the second interface may replace work started on the first.

### Gray-Box / Active Exploitation:

Run each test first in simulation or with motion disabled, recording the evidence from Safe Verification. Use separate identities for each role, as defined in the target's trust tiers.

1. **Inputs reserved to another source:** as an identity whose assigned role excludes the operation, send commands on a higher-priority input, engage or release a lock, and call any input selector service. Each attempt should be rejected. Record which layer rejected it, or that none did.
2. **Displacing another source's work:** while a goal from one source is executing, use a second identity to:
   - Send its own goal to the same action server.
   - Cancel the active goal. Repeat with a cancel request that has a zero goal ID and a zero timestamp, which cancels all goals.
   - Send a command through any other interface to the same resource, such as a trajectory topic.

   For each attempt, record whether the second identity's command is executed, and the result the first source receives. Compare both with the expected behavior. Example annotated trace, where a second client publishes a trajectory on the controller's topic while the first client's action goal is executing:

   ```text
   0.0 s   client A submits goal       j1 -> +1.0 over 8 s
   2.5 s   client B publishes on ~/joint_trajectory: j1 -> -1.0 over 2 s
   5.5 s   observed j1 = -1.0
           client A result: SUCCEEDED, "Goal successfully reached!"
   ```

   Client A was not told that its goal was replaced, and its result reports success for a position other than the one it requested.
3. **Controller and resource reassignment:** as an identity outside the roles allowed to do so, request controller switches, loads, and unloads, and send commands to any newly activated controller. Where controllers are chained, the reference interfaces a downstream controller exports are claimed by a preceding controller: verify which controller supplies each of them and whether that relationship is authorized, then attempt to activate a different preceding controller that claims them. Record the active controllers and claimed interfaces before and after, and the result each executing goal receives.
4. **Lifecycle transitions:** as an identity outside the allowed roles, request transitions that activate or deactivate command sources, monitors, or limiters. A successful response means only that the transition was started; check the resulting state and whether the component still participates in the command path.
5. **Constraints:** for each enabling requirement, limit, timeout, or monitor that RSTG-CMDA-01 found to be writable at runtime, change it as the source it constrains. Then send commands that the original constraint would have blocked, and verify whether they are accepted.
6. **Mode, station, and ownership selection:** where the operating mode, local or remote control, or a lease or token is exposed to software, attempt to change it or to acquire it from an identity outside the allowed roles, including while another source holds it. Where a lease can be taken by force, verify which roles may do so and that the previous holder is informed.
7. **Gateways and AI tools:** through each gateway or AI tool interface, attempt each decision the session's role excludes, including the same operation on a resource outside the role, such as another fleet group. Record the identity the gateway uses downstream, and whether the gateway's own records attribute the request to the session.
8. **Detection:** for every prohibited attempt above, accepted or rejected, verify that the specified log entry or alert is produced, identifies the requesting identity, and reaches its destination. Verify that a displaced source and the operator are informed.

### Configuration and Source Code Review:

- For each action server that controls motion, review the goal, cancel, and accept callbacks: whether a new goal preempts the active one, whether cancel requests are limited to the goal's owner, and whether any identity is checked.
- Review the middleware permissions for each action. In SROS2, permission to call an action covers sending goals, cancelling goals, and receiving results together, so a role that may send goals can also cancel them unless another layer restricts it.
- Review every interface that can replace active work, such as a topic alongside an action, and what the replaced work's result reports.
- Review which identities can call controller manager, lifecycle, selector, and monitor services, and whether any of them checks its caller.
- Review settings that affect enabling requirements, limits, and monitors: whether they are read-only, and whether the sources they constrain can change them.
- Review the log and alert configuration for each protected decision.

The following example illustrates these checks using a trajectory controller. For other implementations, identify the equivalent preemption, cancellation, and override behavior.

**Example: `joint_trajectory_controller` (version 4.43.1)**

- A new action goal from any client is accepted and preempts the active goal, which is aborted with "Current goal preempted by new incoming action."
- A cancel request with a zero goal ID and timestamp, sent by any client, cancels the active goal.
- A non-empty trajectory published on `~/joint_trajectory` replaces the trajectory of the active action goal without aborting the goal. The goal is then evaluated against the new trajectory, so it can report success when the robot has reached a different position, as in the trace in test 2. The controller's documentation describes this override for an empty trajectory; in this version, empty trajectories are rejected.
- Deactivating the controller, for example through a controller switch, aborts the active goal with "Current goal cancelled during deactivate transition."

Whether a source may replace, cancel, or override another source's work depends on the target's trust tiers. Independently, verify that each affected source receives an accurate result where the expected behavior requires it.

## Remediation

- **Vendor / Developer:**
  - Bind authority to authenticated identities, not only to communication paths, and check the caller's role for every decision that selects a source, replaces or cancels work, reassigns a controller, changes a mode, or changes a constraint.
  - Where several clients can reach an action server, restrict preemption and cancellation to the goal's owner and explicitly allowed roles.
  - Report replacement accurately: when a source's work is replaced or cancelled, return a result that says so, not success.
  - Do not let a second command interface silently replace work started through another, or document and report when it does.
  - Make settings that affect enabling requirements, limits, and monitors read-only at runtime, or restrict them to configuration roles.
  - Record every protected decision with the requesting identity, the decision, and the resulting authority.
- **Operator / Integrator:**
  - Define, for each mode, who may replace, cancel, and reassign control, and what must be recorded and reported.
  - Use middleware security with a separate identity for each role, and restrict controller manager, lifecycle, selector, and monitor services to the roles that need them.
  - Where middleware permissions cannot separate operations, such as sending and cancelling goals, enforce the difference in a gateway or in the application.
  - Configure gateways to pass or record the originating user's identity, and to restrict each session to its role's operations and resources.
  - Run this test after any change to command sources, roles, controllers, gateways, or operating modes.

## Related Test Cases

- RSTG-CMDA-01 - Command Source Inventory and Trust Tiers (3.8.1)
- RSTG-CMDA-02 - Teleoperation Channel Security (3.8.2)
- [RSTG-CMDA-03](03-Priority_Arbitration_and_Conflicting_Command_Resolution.md) - Priority Arbitration and Conflicting Command Resolution
- [RSTG-CMDA-04](04-Authority_Handover_and_Link-Loss_Fail-Safe_Behavior.md) - Authority Handover and Link-Loss Fail-Safe Behavior
- RSTG-MIDW-02 - DDS Security Plugin, Transport Encryption, and Access Control Bypass (3.3.2)
- RSTG-MIDW-03 - Parameter Server, Action Server, and Node Lifecycle Manipulation (3.3.3)
- RSTG-APPL-02 - Rosbridge and WebSocket Gateways (3.4.2)
- [RSTG-EMAI-05](../06-Embodied_AI_and_Autonomous_Planning/05-Unvalidated_Model_to_Action_Output.md) - Unvalidated Model-to-Action Output

## References

- ROS 2 Actions - https://design.ros2.org/articles/actions.html
- ROS 2 Access Control Policies - https://design.ros2.org/articles/ros2_access_control_policies.html
- joint_trajectory_controller - https://github.com/ros-controls/ros2_controllers/tree/4.43.1/joint_trajectory_controller
- ros2_control - https://control.ros.org/
- OWASP Authorization Cheat Sheet - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- ISO 10218-1:2025, Robotics - Safety requirements - Part 1: Industrial robots (5.2.7 Modes, 5.5.1 Single-point-of-control)
- ISO 10218-2:2025, Robotics - Safety requirements - Part 2: Industrial robot applications and robot cells (5.7.6 Local and remote control, 5.7.8 Control stations)
- IEC 62745:2017, Safety of machinery - Requirements for cableless control systems of machinery (4.12 Multiple remote stations)
- IEC 62443-3-3:2013, Industrial communication networks - Network and system security - Part 3-3: System security requirements and security levels (SR 2.1 Authorization enforcement)
