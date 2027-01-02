# Robot model sources

Repository links point to earlier versions of the models. Local files may include edits.

| Model | Source and references |
| --- | --- |
| `g1_29dof_with_hand` | [NVlabs SONIC URDF and MJCF](https://github.com/NVlabs/GR00T-WholeBodyControl/tree/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/gear_sonic/data/robot_model/model_data/g1) · [G1 configuration](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/gear_sonic/data/robot_model/instantiation/g1.py) · [Repository license](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/LICENSE) |
| `g1_sonic` | [SONIC training URDF](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/gear_sonic/data/assets/robot_description/urdf/g1/main.urdf) · [Isaac Lab configuration](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/gear_sonic/envs/manager_env/robots/g1.py#L199-L204) · [Repository license](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/1e1ec4f5f27e6c3e03048f693bd7c60cce04afda/LICENSE) |
| `a2` | [Unitree A2 meshes](https://github.com/unitreerobotics/unitree_ros/tree/5994d4faef0a9cadd3287f8de0199a67eeb2a259/robots/a2_description/meshes) · [Repository URDF](https://github.com/MATH-286-Pro/robot_description/blob/fbfbd243f0572c5c1b86f83e43e6d412eb0f2715/urdf/a2-vx300s/a2.urdf) |
| `a2_vx300s` | [Combined URDF](https://github.com/MATH-286-Pro/robot_description/blob/fbfbd243f0572c5c1b86f83e43e6d412eb0f2715/urdf/a2-vx300s/a2-vx300s.urdf) · [Unitree A2](https://github.com/unitreerobotics/unitree_ros/tree/5994d4faef0a9cadd3287f8de0199a67eeb2a259/robots/a2_description) · [Interbotix VX300S](https://github.com/Interbotix/interbotix_ros_manipulators/blob/main/interbotix_ros_xsarms/interbotix_xsarm_descriptions/urdf/vx300s.urdf.xacro) |
| `spot_arm` | [Boston Dynamics Spot with Arm · MuJoCo MJCF](https://github.com/google-deepmind/mujoco_menagerie/blob/75baad4273c9baa79bbafd158a96098831a96b3a/boston_dynamics_spot/spot_arm.xml) |
| `genrobot_das_finger_handheld` | [Repository URDF](https://github.com/MATH-286-Pro/robot_description/blob/fbfbd243f0572c5c1b86f83e43e6d412eb0f2715/urdf/genrobot-das-finger-collector/genrobot-das-finger-collector.urdf) · [GenRobot product page](https://www.genrobot.ai/products/finger) |
| `genrobot_das_finger_robot` | [Repository URDF](https://github.com/MATH-286-Pro/robot_description/blob/fbfbd243f0572c5c1b86f83e43e6d412eb0f2715/urdf/genrobot-das-finger-robot/genrobot-das-finger-robot.urdf) · [GenRobot product page](https://www.genrobot.ai/products/finger) |
| `trossen_vx300s` | [MuJoCo MJCF](https://github.com/google-deepmind/mujoco_menagerie/tree/main/trossen_vx300s) · [Interbotix Xacro](https://github.com/Interbotix/interbotix_ros_manipulators/blob/main/interbotix_ros_xsarms/interbotix_xsarm_descriptions/urdf/vx300s.urdf.xacro) · [Repository URDF](https://github.com/MATH-286-Pro/robot_description/blob/fbfbd243f0572c5c1b86f83e43e6d412eb0f2715/urdf/a2-vx300s/vx300s.urdf) |
| `umi_gripper` | [MuJoCo MJCF](https://github.com/google-deepmind/mujoco_menagerie/tree/main/umi_gripper) · [UMI project](https://umi-gripper.github.io/) · [Repository URDF](https://github.com/MATH-286-Pro/robot_description/blob/fbfbd243f0572c5c1b86f83e43e6d412eb0f2715/urdf/umi_gripper/umi_gripper.urdf) |
| `specialist_handheld` | [specialist_handheld](https://github.com/specialist-ai/specialist_description/tree/v0.1.0/specialist_description/robots/specialist_handheld) (v0.1.0) |
| `specialist_robot` | [specialist_robot](https://github.com/specialist-ai/specialist_description/tree/v0.1.0/specialist_description/robots/specialist_actuated) (v0.1.0) |
| `gripper_xense_robot_el05` | [Xense XTac-UMI G1 MJCF](https://github.com/XenseRobotics-AI/xtac-umi-description/tree/1a01220cd1430b93b71a39f658deca9c457f066d/ros/taccap_slave_description/mjcf) · [MIT](#xense-mit-license) · [Source and third-party notices](#xense-el05-notices) |
| `gripper_xense_handheld` | [Xense XTac-UMI G1 MJCF](https://github.com/XenseRobotics-AI/xtac-umi-description/tree/1a01220cd1430b93b71a39f658deca9c457f066d/ros/taccap_master_description/mjcf) · [MIT](#xense-mit-license) · [Source and third-party notices](#xense-handheld-notices) |
| `gripper_xense_robot_rs00` | [Xense XTac-UMI G1 MJCF](https://github.com/XenseRobotics-AI/xtac-umi-description/tree/1a01220cd1430b93b71a39f658deca9c457f066d/ros/taccap_slave_rs00_description/mjcf) · [MIT](#xense-mit-license) · [Source and third-party notices](#xense-rs00-notices) |

## License for spot_arm

BSD 3-Clause License

Copyright (c) 2021, Clearpath Robotics Inc.
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## License for specialist_handheld and specialist_robot

Copyright 2026 Specialist AI

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.


## License for trossen_vx300s

Copyright (c) 2023, Trossen Robotics
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.


## License for umi_gripper

MIT License

Copyright (c) 2023 Columbia Artificial Intelligence and Robotics Lab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.


## NVlabs SONIC repository license notice (g1_29dof_with_hand and g1_sonic)

```text
================================================================================
DUAL LICENSE NOTICE
================================================================================

This repository is dual-licensed. Different components are under different terms:

1. SOURCE CODE - Apache License 2.0
   All source code, scripts, and software components

2. MODEL WEIGHTS - NVIDIA Open Model License  
   All trained model checkpoints and weights

See below for the full text of each license.

================================================================================
PART 1: SOURCE CODE LICENSE (Apache License 2.0)
================================================================================

Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.


================================================================================
PART 2: MODEL WEIGHTS LICENSE (NVIDIA Open Model License)
================================================================================

NVIDIA OPEN MODEL LICENSE AGREEMENT

Last Modified: October 24, 2025

NVIDIA Corporation and its affiliates ("NVIDIA") grants permission to use machine
learning models under specific conditions. Key permissions include creating
derivative models and distributing them, with NVIDIA retaining no ownership claims
over outputs generated by users.

SECTION 1: DEFINITIONS

1.1 "Derivative Model" means any modification of, or works based on or derived
from, the Model, excluding outputs.

1.2 "Legal Entity" means the union of the acting entity and all other entities
that control, are controlled by, or are under common control with that entity.

1.3 "Model" means the machine learning model, software, and any checkpoints,
weights, algorithms, parameters, configuration files, and documentation that NVIDIA
makes available under this Agreement.

1.4 "NVIDIA Cosmos Model" means a multimodal Model that is covered by this Agreement.

1.5 "Special-Purpose Model" means a Model that is limited to narrow,
purpose-specific tasks.

1.6 "You" or "Your" means an individual or Legal Entity exercising permissions
granted by this Agreement.

SECTION 2: CONDITIONS FOR USE, LICENSE GRANT, AI ETHICS AND IP OWNERSHIP

2.1 Conditions for Use. You must comply with all terms and conditions of this
Agreement. If You initiate copyright or patent litigation against any entity
(including a cross-claim or counterclaim in a lawsuit) alleging that the Model
constitutes direct or contributory infringement, then Your licenses under this
Agreement shall terminate. If You circumvent any safety guardrails or safety
measures built in to the Model without providing comparable alternatives, Your
rights under this Agreement shall terminate. NVIDIA may update this Agreement at
any time to comply with applicable law; Your continued use constitutes Your
acceptance of the updated terms.

2.2 License Grant. Subject to the terms and conditions of this Agreement, NVIDIA
hereby grants You a perpetual, worldwide, non-exclusive, no-charge, royalty-free,
revocable license to publicly perform, publicly display, reproduce, use, create
derivative works of, make, have made, sell, offer for sale, distribute and import
the Model.

2.3 AI Ethics. Your use of the Model must be in accordance with NVIDIA's
Trustworthy AI terms, which can be found at
https://www.nvidia.com/en-us/agreements/trustworthy-ai/terms/.

2.4 IP Ownership. NVIDIA owns the original Model and NVIDIA's Derivative Models.
You own Your Derivative Models. NVIDIA makes no claim of ownership to outputs. You
are responsible for outputs and their subsequent uses.

SECTION 3: REDISTRIBUTION

You may reproduce and distribute copies of the Model or Derivative Models thereof,
with or without modifications, provided that You meet the following conditions:

a. You must include a copy of this Agreement.

b. You must include the following attribution notice, which can appear in the same
location as other third-party notices or license information: "Licensed by NVIDIA
Corporation under the NVIDIA Open Model License."

c. If You are distributing a NVIDIA Cosmos Model, You must also include the phrase
"Built on NVIDIA Cosmos" on the applicable website, in the user interface, in a
blog, in an "about" page, or in product documentation.

d. You may add Your own copyright statement to Your modifications and may provide
additional or different license terms and conditions for use, reproduction, or
distribution of Your modifications or for any Derivative Models as a whole,
provided Your use, reproduction, and distribution otherwise complies with this
Agreement.

SECTION 4: SEPARATE COMPONENTS

The Model may contain components that are subject to separate legal notices or
governed by separate licenses (including Open Source Software Licenses), as may be
described in any files made available with the Model. Your use of those separate
components is subject to the applicable license. This Agreement shall control over
the separate licenses for third-party Open Source Software to the extent that the
separate license imposes additional restrictions. "Open Source Software License"
means any software license approved by the Open Source Initiative, Free Software
Foundation, or similar recognized organization, or a license identified by SPDX.

SECTION 5: TRADEMARKS

This Agreement does not grant permission to use the trade names, trademarks,
service marks, or product names of NVIDIA, except as required for reasonable and
customary use in describing the origin of the Model and reproducing the content of
the notice.

SECTION 6: DISCLAIMER OF WARRANTY

NVIDIA provides the Model on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF
ANY KIND, either express or implied, including, without limitation, any warranties
or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
PARTICULAR PURPOSE. You are solely responsible for reviewing the documentation
accompanying the Model and determining the appropriateness of using the Model, and
You understand that Special-Purpose Models are limited to narrow, purpose-specific
tasks and must not be deployed for uses that are beyond such tasks.

SECTION 7: LIMITATION OF LIABILITY

In no event and under no legal theory, whether in tort (including negligence),
contract, or otherwise, unless required by applicable law (such as deliberate and
grossly negligent acts) or agreed to in writing, will NVIDIA be liable to You for
damages, including any direct, indirect, special, incidental, or consequential
damages of any character arising as a result of this Agreement or out of the use
or inability to use the Model or Derivative Models or outputs (including but not
limited to damages for loss of goodwill, work stoppage, computer failure or
malfunction, or any and all other commercial damages or losses), even if NVIDIA has
been advised of the possibility of such damages.

SECTION 8: INDEMNITY

You will defend, indemnify and hold harmless NVIDIA and its affiliates, and their
respective employees, contractors, directors, officers and agents, from and against
any and all claims, damages, obligations, losses, liabilities, costs or debt, and
expenses (including but not limited to attorney's fees) arising from Your use or
distribution of the Model or Derivative Models or outputs.

SECTION 9: FEEDBACK

NVIDIA may use feedback You provide without restriction and without any
compensation to You.

SECTION 10: GOVERNING LAW

This Agreement will be governed in all respects by the laws of the United States
and of the State of Delaware, without regard to conflict of laws provisions. The
federal and state courts residing in Santa Clara County, California shall have
exclusive jurisdiction over any dispute arising out of this Agreement, and You
hereby consent to the personal jurisdiction of such courts. However, NVIDIA shall
have the right to seek injunctive relief in any court of competent jurisdiction.

SECTION 11: TRADE AND COMPLIANCE

You shall comply with all applicable import, export, trade, and economic sanctions
laws, including without limitation the Export Administration Regulations and
economic sanctions laws implemented by the Office of Foreign Assets Control, that
restrict or govern the destination, end-user and end-use of NVIDIA products,
technology, software, and services.

---

Version Release Date: October 24, 2025

```

## Xense XTac-UMI G1

These terms cover the handheld, RS00 and EL05 models listed above. Include the applicable licenses and notices when distributing models separately. Paths inside the quoted notices refer to the upstream repositories.

Photon changed the model IDs, resource paths, world orientation and tracking frames. All variants use positive opening angles for both fingers. Single and dual handheld models use three slides and a ball joint per hand, segmented convex collision hulls fitted to the visual meshes, master URDF hinges and coupled fingers with scaled EL05 inertias and approximate servo parameters. RS00 and EL05 use the same segmented finger and palm design with model-specific offsets and a spherical lens. The motor uses a cylinder and one box for its housing and connectors. The optional flange retains its original collision mesh. Original visual meshes are unchanged.

### Xense MIT license

```text
MIT License

Copyright (c) 2026 Xense Robotics

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

Third-party notices for imported source files are kept in
ros/taccap_slave_description/LICENSES/ and ros/taccap_master_description/LICENSES/.
```

### EL05 snapshot reference following the same MIT terms

```text
Third-party notices for imported source files are kept in
ros/taccap_description/LICENSES/ and ros/taccap_master_description/LICENSES/.
```

### Xense handheld notices

```text
# TacCap G1 master: source and notices

## Source

The left/right master URDFs and STL meshes come from Xense Robotics' TacCap
viewer project (Apache-2.0). Xense Robotics releases these descriptions and
meshes under this repository's MIT license.

## Third-party notices

- `LICENSES/apache-2.0.txt`: Apache License 2.0 of the source project,
  retained for the imported files.

## Changes from the source files

- `<side>_base_link` moved to the shell rear outer surface with +Z along the
  tool axis; links and joints renamed (`<side>_right_link`, `<side>_left_link`,
  ...).
- Finger frames aligned with the base axes (hinge +X).
- Added the `<side>_follower_link`, `<side>_tracker_link`, `<side>_eef_link`
  and wrist camera frames. The source's PICO puck link is removed; its mesh
  hangs on `<side>_tracker_link` at the same place.
- Visual meshes split per material, with colours matching the hardware, and
  the XENSE fingertip silkscreen added.
- MJCF and USD are generated from the URDFs.
```

### Xense RS00 notices

```text
# TacCap G1 RS00 slave: source and notices

## Current model (RS00)

The left and right URDFs, per-material visual meshes with the XENSE fingertip
silkscreen, collision meshes and physical properties are the Xense TacCap G1
slave model release `slave-v2026.12.05`, kept in
`vendor/taccap_slave_rs00/source/` with source comments removed. [config/upstream.json](config/upstream.json)
records the SHA-256 of every snapshot file. See
[the update workflow](../../docs/UPSTREAM_SLAVE.md).

The geometry of each side is derived from its own RS00 CAD assembly. The right
slave's masses are weighed (930 g bare), with CAD centres of mass and inertia
tensors; the left slave's are mirrored from the right. The robosuite and XTac-UMI license texts remain in the snapshot;
`LICENSES/robosuite.txt` remains in this package.

## Local changes

- Merge the left and right URDF pairs into one prefixable Xacro macro,
  `taccap_g1_slave_rs00`, selected by `side`; the adapter link and joint are optional (`with_mount`).
  Mesh paths become `${mesh_root}/<side>/...`.
- Move `taccap_camera_optical_link` 25.7 mm along the optical axis from
  `taccap_camera_link` to the outer apex of the lens window.
- Add a massless `taccap_imu_link` fixed to `taccap_base_link` with a side-specific offset.
- Preserve mesh bytes, masses, COMs, full inertia tensors, local geometry
  transforms, hinge axes, limits (3.6 N·m RS00 effort) and mimic.
- Generate URDF, MJCF and USD locally per side. MuJoCo actuator, sensor and
  contact settings come from `config/mujoco.xml`, including exclusions for
  internal motor/finger convex-hull overlap.

## EL05 slave

The RobStride EL05 slave (`slave-v2026.10.23`) remains available unchanged in
the separate package `taccap_slave_description`; see its own NOTICE.
```

### Xense EL05 notices

```text
# TacCap G1 slave: source and notices

## Current model (EL05)

The URDF, six visual meshes, collision meshes and physical properties are the
Xense TacCap G1 slave model release `slave-v2026.10.23` (RobStride EL05), kept in
`vendor/taccap_slave/source/` with source comments removed.
[config/upstream.json](config/upstream.json) records the SHA-256 of every
snapshot file. See [the update workflow](../../docs/UPSTREAM_SLAVE.md).

The meshes derive from the Xense 2026.10.15 TacCap CAD; model version
2026.10.23 includes the corrected camera COM. The robosuite and XTac-UMI
license texts remain in the snapshot; `LICENSES/robosuite.txt` remains in this
package. The RS00 slave is the separate package `taccap_slave_rs00_description`.

## Local changes

- Preserve downstream root frames: bare `taccap_base_link`, mounted
  `taccap_mount_link`; remove the snapshot's bare virtual flange and rename the
  mounted flange/joint. Mounted base offset remains +12 mm along Z.
- Retain 1.1 Nm EL05 effort instead of the snapshot's 4 Nm.
- Move `taccap_camera_link` 2.75 mm along −Z to the RS00 camera datum (22.7 mm
  behind the window ring), and `taccap_camera_optical_link` 25.7 mm ahead of it
  to the outer apex of the lens window.
- Generate prefixable Xacro; preserve mesh bytes, masses, COMs, full inertia
  tensors, local geometry transforms, hinge axes, limits and mimic.
- Visuals use per-material parts cut from the imported meshes, coloured like
  the hardware, plus the XENSE fingertip silkscreen; the imported mesh files
  themselves are unchanged.
- Generate MJCF/USD locally from the adapted URDF. MuJoCo actuator, sensor and
  contact settings come from `config/mujoco.xml`, including exclusions for
  internal motor/finger convex-hull overlap.

## Previous model

Earlier releases of this model were a robosuite-derived simulation asset; the
robosuite MIT notice is retained in `LICENSES/robosuite.txt`.
```

### Robosuite license for RS00 and EL05

```text
MIT License

Copyright (c) 2022 Stanford Vision and Learning Lab and UT Robot Perception and Learning Lab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

This software includes the partial implementation of Deepmind Mujoco https://github.com/deepmind/mujoco.
Deepmind Mujoco is licensed under the Apache License, Version 2.0 (the "License");
you may not use the files except in compliance with the License.

You may obtain a copy of the License at
    http://www.apache.org/licenses/LICENSE-2.0
```

### Apache License 2.0

```text
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```
