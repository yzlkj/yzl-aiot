## Description: <br>
Yzl Aiot is the entry point for the YZL-AIoT platform (aiot.yzlkj.com). It routes agents to the northbound integration skill (`yzl-aiot-north`), the southbound device-side C SDK skill (`yzl-aiot-south`), or the legacy open platform skill (`yzl-open-api`, open.yzlkj.com). <br>

When a user says "load yzl-aiot", the entry skill loads both the northbound and southbound skills before answering. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[yzlkj](https://clawhub.ai/user/yzlkj) <br>

### License/Terms of Use: <br>
MIT-0 <br>

## Use Case: <br>
Device operators, integrators, and developers use this entry skill to discover which YZL-AIoT skill applies to their task, install the right one, and understand platform boundaries between aiot.yzlkj.com (northbound/southbound) and the legacy open.yzlkj.com Open API. <br>

### Deployment Geography for Use: <br>
Global <br>

## Known Risks and Mitigations: <br>
Risk: The entry skill may be mistaken for a data or control skill. <br>
Mitigation: It only routes and documents; actual data access and device control live in the northbound, southbound, or legacy skills, each with their own credentials and limits. <br>
Risk: Legacy 1.x commands remain available as a compatibility layer and only work against open.yzlkj.com. <br>
Mitigation: `python tool.py status` / `migrate` explain the boundary; the compatibility layer is removed in 3.0.0. <br>
Risk: Users may load only the entry skill and miss the northbound/southbound details. <br>
Mitigation: The skill instructs the agent to load `yzl-aiot-north` and `yzl-aiot-south` for a generic "load yzl-aiot" request. <br>

## Reference(s): <br>
- [ClawHub release page](https://clawhub.ai/yzlkj/yzl-aiot) <br>
- [YZL AIoT platform](https://aiot.yzlkj.com) <br>
- [Legacy open platform](https://open.yzlkj.com) <br>
- Contact: 089836692518 / 18689850608 <br>

## Skill Output: <br>
**Output Type(s):** [Text, Guidance, Shell commands] <br>
**Output Format:** [Plain text and Markdown] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [Requires python for the bundled tool.py (status/migrate/check-update and the 1.x compatibility layer).] <br>

## Skill Version(s): <br>
2.0.1 (source: server release metadata and artifact _meta.json) <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>
