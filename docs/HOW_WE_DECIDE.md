# How CloudWise decides

These are transparent demonstration rules for the CloudWise project.

## Service model
- If OS-level control is required, recommend **IaaS**, because the workload needs control of the virtual machine operating system.
- Otherwise recommend **PaaS**, because managed application instances reduce infrastructure administration.
- SaaS is included in the cost comparison as a per-user subscription, not selected by the current rule engine.

## Deployment model
- If campus data residency is required and monthly data-out is at most 100 GB, recommend **Private**.
- If campus data residency is required and data-out exceeds 100 GB, recommend **Hybrid**, representing campus-sensitive data with public capacity for additional demand.
- Otherwise recommend **Public**, which offers elastic capacity without a campus-only data constraint.
- Community deployment is part of the cloud concepts syllabus but is not selected by the current heuristic.

## Elasticity
- Large IaaS capacity is 400 requests/second.
- Target utilization is 70%, so effective capacity is 280 requests/second per instance.
- Required instances per hour = max(1, ceiling(requests/second ÷ 280)).
- New capacity is assumed to become available one hour after the scale-up decision. The simulator compares required instances with the prior hour's serving capacity and flags hours where traffic exceeds serving capacity.

## Cost assumptions
- 30 days × 24 hours = 720 hours.
- On-demand IaaS compute is estimated using hourly demand-based Large instances.
- Reserved IaaS uses peak Large instances at a 40% discount for all 720 hours.
- PaaS uses 150 requests/second per instance at 70% utilization and ₹6/hour.
- SaaS is ₹150 per user per month.
- Storage is ₹2/GB-month; data transfer out is ₹5/GB.
- On-premise is amortized as ₹2,40,000 / 36 + ₹3,000 monthly upkeep.
- All prices are fictional ABES Cloud rate-card values; no actual provider billing occurs.

## Limitations to explain in viva
These rules are deterministic teaching heuristics, not a production cloud advisor. The 100 GB hybrid threshold is a project rule. PaaS monthly compute is calculated by summing the hourly PaaS instance requirement and multiplying by 30. Validate assumptions against the problem statement before presenting outputs.
