# Systems Manager — Production Scenarios and Hands-on Labs

## Scenarios
1. **EC2 is running but SSM offline:** Check agent service/version, instance role, endpoint DNS/routes, Region and time.
2. **Session starts but audit log missing:** Check session preferences, destination permissions, KMS and logging configuration; do not assume all sessions are automatically recorded.
3. **Run Command failed on subset:** Compare OS, agent, document permissions, target tags, concurrency, output and network.
4. **Patch job reboots unexpectedly:** Review baseline, reboot option, maintenance window and application HA/drain procedure.
5. **Parameter Store SecureString denied:** Verify parameter path/ARN, ssm:GetParameter, kms:Decrypt, key policy and caller.
6. **State Manager causes configuration conflict:** Identify competing agents/associations and establish one source of truth per setting.
7. **Automation impacts too many nodes:** Add target constraints, approval, concurrency/error threshold and canary stage.
8. **Private subnet node cannot register:** Check required SSM interface endpoints, private DNS, endpoint SG and IAM.

## Labs
Most SSM features have free/paid boundaries depending on capability and node type; verify current pricing. Use a disposable EC2 or local design exercise. EC2 itself incurs charges.

### Lab A — Inspect managed nodes
```bash
aws ssm describe-instance-information
aws ssm describe-instance-associations-status --instance-id "$INSTANCE_ID"
aws ssm list-command-invocations --details
```

### Lab B — Session Manager design
Draw operator → IAM role → SSM service → agent → private EC2. Add session logging to protected destination, KMS, approved documents and audit.

### Lab C — Patch rings
Define dev/canary/prod rings, patch baseline approval delay, maintenance windows, concurrency, reboot policy and compliance exception expiry.

### Lab D — Parameter access
Create a least-privilege policy for one parameter path and explain KMS decrypt requirements for SecureString. Do not put actual secrets in lab notes.

Completion: explain agent identity/network, secure sessions, patch governance and parameter encryption.