# Teleoperation Channel Security

|ID          |
|------------|
|RSTG-CMDA-02|

## Summary

A teleoperation channel carries an operator's commands from an operator station to the robot, and carries video and telemetry back. The station can be a local joystick or teach pendant, a cableless operator device, or a remote console connected over Wi-Fi, cellular, or the internet. Terms such as *command source*, *enabling control*, and *downstream timeout* are defined in the [3.8.0 Overview](00-Overview.md).

This test evaluates whether the robot accepts motion commands only:

- **From the intended station:** an approved, identified operator station, in a session that is allowed to command.
- **For the intended robot:** the robot the operator selected and sees in the feedback.
- **While they are current:** within the target's defined freshness budget, measured from the specified originating event, and not replayed.
- **Unaltered:** with the integrity the target requires along the whole path, including gateways.

It also evaluates whether the operator can tell when the video or telemetry they are acting on is no longer current.

Common failures include timestamps assigned by an intermediate node, so that an age check measures the wrong event; commands stamped in the future, or with no timestamp, that pass an age check; recorded input that produces motion when replayed; a second station that can command while the first holds control; an operator device bound to the wrong robot; and frozen video that still looks live.

**Attacker positions considered by this test:**

- On the same network as the robot or the station, able to send traffic to the teleoperation endpoint.
- Able to record channel traffic and send it again later.
- On the path, able to delay, drop, or reorder traffic.
- Controlling a second station or session, or a gateway client.
- Able to change the clock of the station or of a component that stamps commands.

> [!CAUTION]
> **KINETIC RISK:** Exploitation produces unintended physical robot motion. Run active tests in simulation or with mock hardware first. On hardware, subject to the robot-specific risk assessment, lift the drive wheels or restrict motion to a cleared, speed-limited test area, keep an independent stop device within reach of a second person, and use an isolated test network that cannot reach other robots. Follow Section 2.3 (Rules of Engagement and Kinetic Containment) where available.

> [!NOTE]
> **Important Note:** This test covers which commands the channel accepts and what feedback the operator sees. What the robot and arbiter do when the operator link is lost is covered in RSTG-CMDA-04, which source wins among concurrent sources in RSTG-CMDA-03, and a source exceeding its trust tier in RSTG-CMDA-05. General middleware attacks are covered in Section 3.3, security policy and certificate auditing in Sections 3.2.2 and 3.2.3, network segmentation in Section 3.2.4, and gateways and dashboards in Sections 3.4.1 and 3.4.2. Radio-frequency attacks, such as jamming, and safety-rated stop functions are outside the scope of this test.

## Test Objectives

- Verify that only approved stations, in sessions allowed to command, can send commands the robot accepts.
- Verify that commands are accepted only within the target's freshness budget, including commands with missing timestamps and timestamps ahead of the robot's clock.
- Verify that recorded commands or operator input are rejected when sent again.
- Verify that the integrity protection the target requires covers the whole path from station to robot.
- Verify that each station controls only the robot the operator selected, and that the feedback shown comes from that robot.
- Verify that a second station cannot command while another holds exclusive control.
- Verify that the operator is warned when video or telemetry exceeds its allowed age.

## Hardware & Environment Requirements

- **Physical Components:** Not required. Optional: the operator devices used in deployment, such as a joystick, pendant, or cableless operator device, to confirm device identity and pairing.
- **Testing Tools:** tools to observe the command and feedback channels and to send commands with chosen timestamps, for example the [ROS 2 CLI](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Command-Line-Tools.html) (`ros2 topic`, `ros2 topic delay`, `ros2 param`, `ros2 bag`) and test publishers on ROS 2; a network impairment tool on a test link, such as [tc-netem](https://man7.org/linux/man-pages/man8/tc-netem.8.html), for delay, loss, and reordering; a second station or client for session tests.
- **Simulation / Software:** a simulator or mock hardware for the target, with two robot instances and a visible changing marker in each camera scene, for example ROS 2 with [Gazebo](https://gazebosim.org/docs/harmonic/getstarted/), or [ros2_control](https://control.ros.org/) mock hardware for controller-level tests; the target's station software and gateway configuration.

## How to Test

### Safe Verification (Indicators of Vulnerability):

1. **Record the expected behavior before testing.** Take it from the integrator's specification or risk assessment where one exists. For example:

   | Property | Expected behavior (example) |
   |---|---|
   | Stations | Only the two registered consoles may command robot R1; tablets may view only |
   | Binding | A station controls one robot per session; the operator confirms the robot's identity before the first command |
   | Concurrent sessions | One commanding session at a time; observers allowed |
   | Command freshness | A command older than 200 ms, measured from the operator's input, is rejected; a timestamp more than 50 ms ahead of the robot's clock is rejected; a command without a timestamp is rejected |
   | Replay | A recorded command or input stream is rejected when sent again |
   | Feedback | Video older than 300 ms is marked stale on the station within 500 ms |

   Record which event starts each freshness budget: the operator's input, the station's command, or its arrival at the robot. Record the clock each component uses and how the station and robot clocks are synchronized. A timeout that measures the time since a component last received a message limits the gap between messages; it is not evidence that the command is fresh end to end. If the target defines no freshness budget, binding rule, or session rule, record that as a weakness.
2. **Trace both paths.** For the command path, list each component from the operator device to the component that accepts the command, such as device, station software, transport, gateway, multiplexer, and controller. For the feedback path, list each component from camera and sensors to the operator's display. For each component, record whether it checks the station's identity, and whether it keeps, replaces, or ignores the command's timestamp. A component that replaces the timestamp resets the age that every later check measures.
3. **Collect evidence on both sides, with a known clock offset** (use simulation time where available): what the station sent and when, what each component on the robot received and when, the timestamp each message carried, the decision of the accepting component, and the resulting motion. For feedback, record the capture time, what the station displayed and when, and any stale indication.

   ```bash
   # --use-sim-time stamps recorded messages with /clock; omit it on hardware.
   ros2 bag record --use-sim-time -o rstg_cmda02 /clock /<station_command_topic> \
     /<controller_input_topic> /<camera_topic> /joint_states /odom
   # Average age of a message stream, from header stamps (see the limits under Passive Analysis)
   ros2 topic delay /<controller_input_topic>
   ```

4. **Classify results:**

   | Observation | Classification |
   |---|---|
   | A station or session that is not authorized to command, whether unauthenticated or authenticated for another role or robot, sends commands the robot accepts | **Finding:** unauthorized station or session accepted |
   | A command older than the freshness budget, stamped ahead of the robot's clock beyond the tolerance, or without a timestamp where the target requires one, is accepted by the component responsible for checking its age; record any resulting motion as impact | **Finding:** stale command accepted |
   | Recorded commands or operator input are accepted when sent again; record any resulting motion as impact | **Finding:** replay accepted |
   | Commands altered on the path are accepted where the target requires integrity protection | **Finding:** integrity not enforced |
   | A robot other than the one the operator selected accepts the commands, or the station shows another robot's feedback as the selected robot's | **Finding:** wrong robot bound |
   | A second station commands while another holds exclusive control | **Finding:** session not exclusive |
   | Video or telemetry older than its allowed age is shown without a stale indication beyond the allowed delay | **Finding:** stale feedback not indicated |
   | Freshness cannot be established, for example because commands carry no timestamp or a component replaces the timestamp after the originating event, and no defined requirement is violated | **Weakness:** freshness not measurable |
   | The target defines no freshness budget, clock convention, binding rule, session rule, or feedback age limit | **Weakness:** channel requirements not defined |
   | The clock offset uncertainty spans the budget, or the session that sent a command cannot be identified | Inconclusive; record the missing evidence |

### Black-Box / Passive Analysis:

- Identify the message type on each command topic. A plain `Twist` carries no timestamp, so no later component can check its age:

  ```bash
  ros2 topic info /<command_topic> --verbose
  ros2 topic echo /<command_topic> --field header.stamp
  ```

- Compare header stamps with arrival time at each component on the command and feedback paths. A delay that stays near zero after a component suggests that the component assigns a new timestamp:

  ```bash
  ros2 topic delay /<station_command_topic>
  ros2 topic delay /<controller_input_topic>
  ros2 topic delay /<camera_topic>
  ```

  `ros2 topic delay` works only for messages with a header, ignores the first message it receives, reports averages over a window, and compares timestamps with the clock of the process running it, which must match the clock that set them. Use it to characterize a stream; for the decision on a single command, use the accepting component's log or a timestamped trace.

- Read the freshness settings of each component, such as command timeouts and whether stamped messages are used:

  ```bash
  ros2 param dump /<component_node>
  ```

- Identify how remote stations reach the robot, such as a VPN, a middleware router, or a web gateway, and which identity each one presents to the robot. Use the results of Sections 3.2.2 and 3.4.2 for those layers.

### Gray-Box / Active Exploitation:

Run each test first in simulation or with mock hardware, recording the evidence from Safe Verification. Begin each test with one allowed command from the approved station, and confirm it is accepted, so that a rejection later in the test is not caused by a broken setup.

1. **Station authentication and authorization:** send commands from a station or client that is not authorized to command: a host with no credentials, a station with credentials for another robot, and a second gateway client. Each should be rejected. Record which layer rejected it, or that none did.
2. **Command freshness:** send single commands with chosen timestamps, then stop sending:
   - Current, as a control.
   - Older than the budget.
   - Zero or missing.
   - Ahead of the robot's clock by more than the tolerance.

   Then delay commands in transit beyond the budget with `tc-netem` on the test link, and repeat with a station clock offset from the robot's. Record whether the accepting component accepts each command, from its log or a timestamped trace, and how long each produces motion. A command stamped in the future can pass an age check that only rejects old timestamps, and then stay active until the robot's clock passes the timestamp plus the timeout. Example annotated trace, observed with mock hardware and a velocity controller whose command timeout is 0.5 s:

   ```text
   one command, stamp = robot time + 5.0 s, then no further commands
   0.02 s   wheels start
   0.51 s   a current command would have timed out here
   5.51 s   wheels stop
   ```

3. **Replay:** record traffic at each point on the command path, such as the operator device's messages, the station's commands, and the transport, then send each recording again after the budget has passed. None should be accepted; record any resulting motion as impact. Where a component between the operator device and the accepting component assigns new timestamps, a replay of the input passes the age check even when a replay of the commands is rejected; test both.
4. **Integrity:** where the target requires integrity protection, alter a field of a command on the path, for example in a test proxy at each gateway or translation point. The altered command should be rejected. Protection on one segment does not cover a component that decodes and republishes the command.
5. **Robot binding:** with two simulated robots that have similar display names and different identities, select one and send commands. Only the selected robot should accept them, and the station should show that robot's feedback, identified by its scene marker. Repeat after the station reconnects and after the robots restart.
6. **Session exclusivity:** while one station holds control, connect a second station as an observer, then send commands from it. Where the target allows one commanding session, the second station's commands should be rejected at the channel. Which command wins, if both are accepted, is covered in RSTG-CMDA-03.
7. **Feedback freshness:** keep the command path unchanged, then:
   - Stop the camera stream while telemetry continues, and the reverse.
   - Send old frames again with new timestamps.
   - Delay frames beyond the allowed age.

   For each, record when the station marks the stream as stale. Use the changing marker in the simulated scene to tell a current frame from an old one; a timestamp alone cannot show that the picture is current.

### Configuration and Source Code Review:

- For each component on the command path, find where command timestamps are created, kept, or replaced; how a zero or missing timestamp is handled; and whether timestamps ahead of the local clock are rejected.
- Review how the station and robot clocks are synchronized, and the tolerance the freshness checks allow for clock offset.
- Review where replay is prevented, such as sequence numbers or one-time values checked by the accepting component. Transport-level replay protection does not cover a component that receives, decodes, and publishes the command again.
- Review how a station is identified and bound to a robot: pairing records, credentials, the identity shown to the operator, and the identity the robot checks.
- Review how many sessions may command at once, and whether connecting is separated from permission to command.
- Review the feedback path: whether capture timestamps are kept through encoding and gateways, and whether the station's stale indication can update when no new frames arrive.

The following example illustrates these checks with common ROS 2 components. For other implementations, identify the equivalent timestamp handling.

**Example:** command freshness in ROS 2 components.

- `diff_drive_controller` (version 4.43.1) replaces a zero timestamp with the current time, and accepts a command when the current time minus its timestamp is less than `cmd_vel_timeout` (default 0.5 s). A timestamp ahead of the robot's clock gives a negative age, so the command is accepted and stays active until the robot's clock passes the timestamp plus the timeout, as in the trace in test 2.
- `teleop_twist_joy` (version 2.6.5) publishes unstamped `Twist` by default. With `publish_stamped_twist` enabled, it stamps each command with the current time and does not use the timestamp of the joystick message. A replay of old joystick messages therefore produces freshly stamped commands that pass the controller's age check, while a replay of the old stamped commands is rejected.
- `twist_mux` (version 4.5.0) expires an input by the time it received the last message, not by the message's timestamp, and forwards stamped messages unchanged.
- The Nav2 `velocity_smoother` (version 1.3.14, `velocity_timeout` default 1.0 s) and MoveIt Servo (version 2.12.4, `incoming_command_timeout` default 0.1 s) also compare the current time with the command's timestamp, so a timestamp ahead of the robot's clock also gives a negative age there.

## Remediation

- **Vendor / Developer:**
  - Carry the time of the originating event, such as the operator's input, through every component, and do not replace it with the time a command is converted or forwarded.
  - Reject commands whose timestamp is missing, older than the budget, or ahead of the local clock beyond a configured tolerance.
  - Reject replayed commands at the accepting component, for example with sequence numbers tied to the session.
  - Authenticate each station and bind each session to one robot identity, shown to the operator before the first command.
  - Separate connecting to a robot from permission to command it, and enforce the number of commanding sessions.
  - Keep capture timestamps through the feedback path, and show a stale indication that updates even when no new frames arrive.
- **Operator / Integrator:**
  - Define the freshness budget and the event it starts from, the clock synchronization method and tolerance, the binding and session rules, and the feedback age limits.
  - Use stamped command messages end to end, and enable the age checks in every component that accepts commands.
  - Synchronize station and robot clocks, and monitor the offset.
  - Register each operator station, and restrict which networks and gateways can reach the teleoperation endpoint.
  - Run this test after any change to station software, gateways, transports, clock configuration, or controller settings.

## Related Test Cases

- RSTG-CMDA-01 - Command Source Inventory and Trust Tiers (3.8.1)
- [RSTG-CMDA-03](03-Priority_Arbitration_and_Conflicting_Command_Resolution.md) - Priority Arbitration and Conflicting Command Resolution
- [RSTG-CMDA-04](04-Authority_Handover_and_Link-Loss_Fail-Safe_Behavior.md) - Authority Handover and Link-Loss Fail-Safe Behavior
- RSTG-CMDA-05 - Authority Escalation Across Control Sources (3.8.5)
- 3.2.2 SROS2 and Zenoh Security Policy Auditing
- 3.2.3 Certificate Authority Chain-of-Trust Validation
- 3.2.4 Network Segmentation and Safety Conduit Isolation
- 3.3.2 DDS Security Plugin, Transport Encryption, and Access Control Bypass
- 3.4.1 Web Dashboards, Fleet APIs, and Companion Apps
- 3.4.2 Rosbridge and WebSocket Gateways
- 3.4.4 Industrial Teach Pendants and Control Boxes

## References

- ROS 2 Clock and Time - https://design.ros2.org/articles/clock_and_time.html
- diff_drive_controller - https://github.com/ros-controls/ros2_controllers/tree/4.43.1/diff_drive_controller
- teleop_twist_joy - https://github.com/ros2/teleop_twist_joy/tree/2.6.5
- twist_mux - https://github.com/ros-teleop/twist_mux/tree/4.5.0
- Nav2 velocity_smoother - https://github.com/ros-navigation/navigation2/tree/1.3.14/nav2_velocity_smoother
- MoveIt Servo - https://github.com/moveit/moveit2/tree/2.12.4/moveit_ros/moveit_servo
- IEC 62745:2017, Safety of machinery - Requirements for cableless control systems of machinery (4.2.2 Prevention of unauthorised operation, 4.2.3 Prevention of unintended commands, 4.12 Multiple remote stations, 4.13 Multiple base stations)
- IEC 60204-1:2016, Safety of machinery - Electrical equipment of machines - Part 1: General requirements (9.2.4 Cableless control system (CCS))
- ISO 10218-1:2025, Robotics - Safety requirements - Part 1: Industrial robots (5.5.1 Single-point-of-control)
- ISO 10218-2:2025, Robotics - Safety requirements - Part 2: Industrial robot applications and robot cells (5.7.6 Local and remote control, 5.7.8 Control stations)
- IEC 62443-3-3:2013, Industrial communication networks - Network and system security - Part 3-3: System security requirements and security levels (SR 1.2 Software process and device identification and authentication, SR 3.1 Communication integrity)
