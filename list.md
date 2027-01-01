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
