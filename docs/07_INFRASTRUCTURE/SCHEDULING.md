# Infrastructure — Scheduling

**Classification:** Recommendation  
**Status:** Active  
**Scope:** Jobs, cron, workflows, and timing

## Definition

**Scheduling infrastructure** orchestrates when work happens — recurring jobs, delayed tasks, workflow steps, and deadlines.

## Components

- Cron and periodic job runners
- Workflow engines
- Task queues with scheduling
- Deadline and reminder systems

## Requirements

- Scheduled jobs are registered and documented
- Failures are retried per policy
- Orphaned schedules are cleaned on system retirement

## Related Documents

- [Taxonomy — Workflow](../08_TAXONOMY/WORKFLOW.md)
- [Taxonomy — Task](../08_TAXONOMY/TASK.md)
