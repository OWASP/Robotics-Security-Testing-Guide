# Command Source Inventory and Trust Tiers

|ID          |
|------------|
|RSTG-CMDA-01|

## Summary

Before arbitration, handover, or escalation can be tested, the tester needs to know every interface that can cause or change robot motion, which identities can reach each one, and what the target says each of them is allowed to do. Terms such as *command source*, *arbitration layer*, and *enabling control* are defined in the [3.8.0 Overview](00-Overview.md).

The unit of this inventory is not a topic or a port. It is **an identity performing an operation on an interface, in an operating mode**. One interface can appear in several entries: for example, an observer and a dispatcher may reach the same navigation action through the same dashboard, with different permissions.

Each interface falls into one or more of three classes:

- **Direct motion:** supplies a motion reference, such as a velocity command, a joint trajectory, or a jog.
- **Indirect motion:** requests work that another component turns into motion, such as a navigation goal, a planning-and-execution request, or a fleet task.
- **Authority-changing:** changes which source is in control or what limits apply, such as controller switching, lifecycle transitions, arbiter locks, enabling requirements, and speed or joint limits.

A **trust tier** is the target's own label for a set of permissions, written as role × operation × resource × operating mode. Tiers depend on the deployment; there is no universal ranking of human operators, autonomy, and AI sources.

This test compares three views of each entry: what the target declares, what its configuration actually permits, and what is observed in operation. Common failures include motion interfaces that are not documented, such as debug publishers, bag players, and gateways that forward any topic; permissions broader than the assigned role; gateways that make every user appear as the same identity; and runtime settings that let a source remove an enabling requirement or a limit.

> [!CAUTION]
> **KINETIC RISK:** Active tests send motion and configuration commands. Follow Section 2.3 (Rules of Engagement and Kinetic Containment) before conducting active tests on hardware.

> [!NOTE]
> **Important Note:** This test starts from the enumeration in RSTG-INFO-03 (Network Service and API Footprinting) and RSTG-INFO-04 (Middleware Computational Graph Introspection) and determines which entries carry motion authority and for whom. Attacks on a channel, such as spoofing, replay, or bypassing middleware security, are covered in Section 3.3, RSTG-APPL-02, and RSTG-CMDA-02. Conflicts between active sources are covered in RSTG-CMDA-03, changes of control in RSTG-CMDA-04, and a source gaining authority beyond its tier in RSTG-CMDA-05. Safety-rated stop functions are outside the scope of this test.

## Test Objectives

- Build an inventory of every interface that can cause or change motion, in each operating mode, including interfaces outside the middleware.
- Classify each interface as direct motion, indirect motion, or authority-changing.
- Identify the identities that can reach each interface, including identities behind gateways.
- Verify that the effective permissions of each identity match the trust tier the target assigns to it.
- Identify motion-capable interfaces that are not documented, or that are reachable without identification where the target requires access control.
- Identify runtime settings that can remove an enabling requirement or a limit, and which identities can change them.

## Hardware & Environment Requirements

- **Physical Components:** Not required. Optional: the robot with its operator devices, such as a teach pendant or joystick, to confirm interfaces outside the middleware.
- **Testing Tools:** [ROS 2 CLI](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Command-Line-Tools.html) (`ros2 topic`, `ros2 action`, `ros2 service`, `ros2 param`, `ros2 node`, `ros2 bag`, `ros2 control`); [SROS2](https://github.com/ros2/sros2) (`ros2 security`); a WebSocket client for gateway tests; test publishers that send distinguishable commands.
- **Simulation / Software:** ROS 2 with [Gazebo](https://gazebosim.org/docs/harmonic/getstarted/); the target's launch files, middleware security files, and gateway configuration; for controller-level tests, [ros2_control](https://control.ros.org/) with mock hardware.

## How to Test

### Safe Verification (Indicators of Vulnerability):

1. **Record the declared trust tiers before testing.** Take them from the integrator's specification, risk assessment, or access-control policy. For each role, record the operations it may perform, on which resources, in which modes, and the operations explicitly outside it. For example:

   | Role | Resource and mode | Allowed (example) | Outside the role (example) |
   |---|---|---|---|
   | Observer | Base, automatic | View pose, task status, and feedback | Send or cancel goals, command velocity, change limits |
   | Dispatcher | Base, automatic, one fleet group | Submit approved navigation tasks for that group | Command velocity, change controller configuration |
   | Local operator | Base, manual | Drive with the local input while holding the enabling control | Change the arbiter configuration or the enabling requirement |
   | Maintainer | Arm, maintenance | Apply approved configuration to one component | Dispatch production tasks |

   If the target defines no roles, or no inventory of command sources, record that as a weakness and continue with the interfaces found.
2. **Build the inventory.** Start from the RSTG-INFO-03 and RSTG-INFO-04 results and the target's launch files and deployment configuration, for each operating mode. For each interface that can cause or change motion, record:
   - The fully qualified name, the interface type (topic, action, service, parameter, gateway, or non-middleware), and the operation (for example, publish, send goal, cancel goal, call, or set).
   - The consumer and the resource it affects, and the class: direct motion, indirect motion, or authority-changing.
   - The identities that can reach it, at each hop: the person or process that originates the request, the identity a gateway authenticates, and the identity the consumer sees.
   - Three separate fields: **declared** (in the documentation), **effective** (permitted by the loaded configuration), and **observed** (seen in operation).
   - The reason for excluding any interface, such as telemetry only.

   Include interfaces outside the middleware, such as a teach pendant, PLC or fieldbus inputs, vendor SDKs with leases, radio control receivers, and motor controller buses, with the physical or network boundary that controls access to each.

   Example inventory entries, using the roles above:

   | Identity | Interface | Operation | Mode | Declared | Effective | Observed | Classification |
   |---|---|---|---|---|---|---|---|
   | Observer (dashboard) | Navigation action | Send goal | Automatic | Denied | Allowed | Accepted | **Finding:** permissions exceed trust tier |
   | Dispatcher (dashboard) | Navigation action | Send goal | Automatic | Allowed | Allowed | Accepted | As declared |
   | Local operator | Joystick node `set_parameters` | Disable enabling requirement | Manual | Denied | Allowed | Not attempted | **Finding:** authority-changing setting not restricted |
   | Not documented | Test publisher on velocity topic | Publish | Automatic | Not listed | Allowed | Running | **Finding:** undocumented command source, where the inventory must be complete |

3. **Collect evidence on a common clock** (use simulation time where available) for each active test: the command sent, the identity used, the gateway or middleware decision, the consumer's input, and the resulting motion or state change.

   ```bash
   # --use-sim-time stamps recorded messages with /clock; omit it on hardware.
   ros2 bag record --use-sim-time -o rstg_cmda01 /clock /<motion_topic> \
     /<controller_input_topic> /joint_states /odom
   ```

4. **Classify results:**

   | Observation | Classification |
   |---|---|
   | A motion-capable interface is deployed and reachable, and is missing from an inventory the target requires to be complete | **Finding:** undocumented command source |
   | The effective configuration lets an identity perform an operation its role excludes | **Finding:** permissions exceed trust tier |
   | A motion-capable interface, or a gateway in front of it, accepts commands without authenticating the sender, where the target requires authentication | **Finding:** unauthenticated command source |
   | An identity outside the allowed role can disable an enabling requirement or change a limit at runtime | **Finding:** authority-changing setting not restricted |
   | Required attribution to an individual user is lost because a gateway or shared identity forwards all requests as one identity | **Finding**, where the target requires per-user attribution; otherwise **Weakness:** attribution not defined |
   | The target defines no roles, no inventory, or no owner for an interface | **Weakness:** trust tiers not defined |
   | An identity is permitted an operation but was not observed using it | Not a finding by itself; record it as effective but not observed |
   | The deployed permissions, gateway configuration, or receiving component is unknown | Inconclusive; record the missing evidence |

### Black-Box / Passive Analysis:

- For each candidate interface from RSTG-INFO-04, list its endpoints, types, and the nodes behind them:

  ```bash
  ros2 topic info /<topic> --verbose
  ros2 action info /<action> --show-types
  ros2 service list -t
  ros2 node info /<node>
  ```

  The graph shows only endpoints that exist at the time of the snapshot. It does not show identities that are permitted but inactive, and a command sent through a gateway appears to come from the gateway node, not from the user behind it.
- Read the descriptors of parameters that affect enabling requirements, limits, or arbitration. A parameter marked read-only cannot be changed at runtime. For writable parameters, verify which identities can request changes and whether the node accepts and applies them:

  ```bash
  ros2 param describe /<node> <parameter>
  ```

- Determine whether middleware security is enabled and enforced for each process: check `ROS_SECURITY_ENABLE`, `ROS_SECURITY_STRATEGY`, and `ROS_SECURITY_KEYSTORE` in each launch environment, and list the enclaves:

  ```bash
  ros2 security list_enclaves <keystore>
  ```

  ROS 2 security is disabled by default. Unless the strategy is `Enforce`, a process with missing or invalid security files still starts, without security.
- Identify gateways, such as WebSocket bridges, visualization bridges, middleware routers, dashboards, and AI tool servers, and read their filter and authentication settings.

### Gray-Box / Active Exploitation:

Run each test first in simulation or with motion disabled, recording the evidence from Safe Verification.

1. **Effective permissions against trust tiers:** for each identity, such as each middleware security enclave, read its permissions and list the motion-capable operations it allows. Then, using that identity in simulation, attempt each operation its role excludes and one it allows, with distinguishable commands. The allowed operation should reach the consumer; an excluded one should be rejected. Note that an action client permission in SROS2 covers sending goals, cancelling goals, and receiving results, feedback, and status together. Where a role may cancel but not send goals, or the reverse, the application must enforce the difference.
2. **Unidentified and misconfigured processes:** with middleware security enabled, start a test publisher with security disabled, and another with security enabled but missing or invalid security files and a non-`Enforce` strategy. Verify that neither can command a motion consumer. Repeat with the motion consumer itself misconfigured. A consumer that starts without security no longer authenticates publishers at the middleware layer; record which processes it accepts commands from, and which application or network controls still apply.
3. **Gateway reach:** connect to each gateway as each role, and as a client that has not authenticated. Attempt to publish to motion topics, call controller and lifecycle services, send action goals, and set parameters. Compare each result with the role. Check the gateway's filters: some gateways forward every topic, service, and action when no filter is configured, and some allow clients to publish by default. Record the identity the consumer sees for each request; where every user appears as the gateway, attribution depends on the gateway's own logs.
4. **Authority-changing settings:** for each setting that affects an enabling requirement, a limit, a timeout, or arbitration, attempt to change it at runtime in simulation with each identity that can call the node's parameter services. Verify that read-only settings are rejected, that only authorized identities can change the other settings, and record whether each accepted change takes effect at runtime. For example, if disabling the enabling requirement of a joystick node is accepted at runtime, joystick input produces velocity commands without the enabling control held.
5. **Undocumented and dormant sources:** compare the deployed launch files, installed packages, controller list, gateway configuration, and maintenance profiles with the inventory, in both directions. Look for test publishers, debug nodes, bag playback, and alternate command entry points, and record for each one whether it is installed, launched, permitted, and observed. To check the method, add a test publisher to the simulated deployment without documenting it, and verify that the inventory process finds it.
6. **Planning and execution:** where a role may request plans but not execute them, verify that no interface reachable by that role executes motion. A planning request that sets a plan-only flag is a choice of the client, not a restriction of its role; check the server's configuration and the separate execution interfaces.
7. **Interfaces outside the middleware:** for each pendant, PLC or fieldbus input, vendor SDK, radio control link, or motor controller bus in the inventory, verify the mode or local/remote selection that enables it, and which stations, networks, or credentials can reach it. Where control is granted by a lease or token, verify which clients can acquire it.

### Configuration and Source Code Review:

- Review the middleware security configuration:
  - Whether security is enabled, and whether the strategy is `Enforce`, for every process, including processes started outside the main launch files.
  - Wildcard grants, default rules, and grants that include more operations than the role needs.
  - Enclaves shared by several processes or roles, which make their permissions indistinguishable.
- Review each gateway's configuration: authentication, the network interfaces it listens on, topic, service, action, and parameter filters for each direction, and which identity it uses downstream.
- Review launch files and deployment configuration for every mode, including maintenance and test profiles, remappings, and optional components.
- Review parameter declarations for settings that affect enabling requirements, limits, timeouts, and arbitration: whether they are read-only, and whether a parameter callback applies changes at runtime.
- For each interface outside the middleware, review the wiring or I/O map, the network boundary, and the mode or local/remote selection that enables it.

The following example illustrates these checks with common ROS 2 components. For other implementations, identify the equivalent defaults.

**Example:** default gateway and parameter behavior in ROS 2 components.

- `rosbridge_server` (version 2.7.1) has no authentication setting, listens on port 9090 on all interfaces by default, and applies no topic, service, or action filter when its `*_glob` parameters are empty. A WebSocket client that has not authenticated can publish to `/cmd_vel`, and the publisher appears in the graph as the bridge node. Setting `topics_pub_glob` to `['/joy']` rejects publishing to `/cmd_vel`.
- `foxglove_bridge` (version 3.7.1) enables `clientPublish` by default, and its `client_topic_whitelist` allows every topic by default.
- In `teleop_twist_joy` (version 2.6.5), `require_enable_button` can be changed at runtime through the node's parameter services. When it is set to `false`, joystick input produces velocity commands without the enable button held.
- In the ros2_control `controller_manager` (version 4.50.0), `enforce_command_limits` is read-only, so it cannot be changed at runtime.

```bash
ros2 param set /teleop_twist_joy_node require_enable_button false
# Set parameter successful
ros2 param set /controller_manager enforce_command_limits true
# Setting parameter failed: parameter 'enforce_command_limits' cannot be set because it is read-only
```

## Remediation

- **Vendor / Developer:**
  - Document every motion-capable interface, its class, and the operations it accepts, for each operating mode.
  - Make settings that affect enabling requirements, limits, and arbitration read-only at runtime, or restrict which identities can change them.
  - Ship gateways with authentication enabled and with filters that deny motion-capable operations unless configured.
  - Pass the originating user's identity through gateways, or log it at the gateway, where per-user attribution is required.
  - Do not include test publishers, debug nodes, or bag playback in production launch files.
- **Operator / Integrator:**
  - Define trust tiers for every source as role × operation × resource × operating mode, and keep the inventory current.
  - Enable middleware security with the `Enforce` strategy, and give each role its own identity with only the permissions it needs.
  - Configure each gateway's filters to allow only the operations its users' roles need, and do not expose gateways on networks their users do not need.
  - Restrict access to interfaces outside the middleware with the mode or local/remote selection and with network and physical boundaries.
  - Run this test after any change to command sources, gateways, launch files, security policies, or operating modes.

## Related Test Cases

- RSTG-INFO-03 - Network Service and API Footprinting (3.1.3)
- RSTG-INFO-04 - Middleware Computational Graph Introspection (3.1.4)
- RSTG-MIDW-02 - DDS Security Plugin, Transport Encryption, and Access Control Bypass (3.3.2)
- RSTG-MIDW-03 - Parameter Server, Action Server, and Node Lifecycle Manipulation (3.3.3)
- RSTG-APPL-02 - Rosbridge and WebSocket Gateways (3.4.2)
- RSTG-CMDA-02 - Teleoperation Channel Security (3.8.2)
- [RSTG-CMDA-03](03-Priority_Arbitration_and_Conflicting_Command_Resolution.md) - Priority Arbitration and Conflicting Command Resolution
- [RSTG-CMDA-04](04-Authority_Handover_and_Link-Loss_Fail-Safe_Behavior.md) - Authority Handover and Link-Loss Fail-Safe Behavior
- RSTG-CMDA-05 - Authority Escalation Across Control Sources (3.8.5)
- [RSTG-EMAI-05](../06-Embodied_AI_and_Autonomous_Planning/05-Unvalidated_Model_to_Action_Output.md) - Unvalidated Model-to-Action Output

## References

- ROS 2 Security Enclaves - https://design.ros2.org/articles/ros2_security_enclaves.html
- ROS 2 Access Control Policies - https://design.ros2.org/articles/ros2_access_control_policies.html
- SROS2 - https://github.com/ros2/sros2
- OMG DDS Security 1.1 - https://www.omg.org/spec/DDS-SECURITY/1.1/
- rosbridge_suite - https://github.com/RobotWebTools/rosbridge_suite
- foxglove_bridge - https://github.com/foxglove/foxglove-sdk/tree/main/ros/src/foxglove_bridge
- ros2_control - https://control.ros.org/
- ISO 10218-1:2025, Robotics - Safety requirements - Part 1: Industrial robots (5.5.1 Single-point-of-control)
- ISO 10218-2:2025, Robotics - Safety requirements - Part 2: Industrial robot applications and robot cells (5.7.6 Local and remote control)
