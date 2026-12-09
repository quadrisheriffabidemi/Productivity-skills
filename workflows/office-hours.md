# Office Hours - Design Review Workflow

## Purpose
Push back on ideas before code is written. Write design docs that capture the problem, proposed solution, trade-offs, and implementation approach.

## When to Use
- Before starting any new feature implementation
- When you have an idea but aren't sure about the approach
- When you need to validate assumptions

## Workflow

### Step 1: State Your Idea
Describe what you want to build and why. Be specific about:
- The problem you're solving
- The proposed solution
- Any constraints or requirements

### Step 2: Challenge Round
Answer these questions:
1. What are 3 ways this could go wrong?
2. What assumptions are you making that might not hold?
3. What are simpler alternatives you've considered?
4. What's the smallest version of this that could work?

### Step 3: Design Document
Create a design doc with these sections:
- **Problem Statement**: Clear description of what needs to be solved
- **Proposed Solution**: How you plan to solve it
- **Alternatives Considered**: Other approaches and why they weren't chosen
- **Trade-offs**: What you gain and what you give up
- **Implementation Plan**: Step-by-step approach
- **Open Questions**: Things you're still unsure about

### Step 4: Review Checkpoint
Before proceeding to implementation:
- [ ] All open questions are resolved or documented
- [ ] Trade-offs are acceptable
- [ ] Implementation plan is concrete enough to start
- [ ] You can explain this to someone else clearly

## Tips
- Spend at least 10 minutes on the Challenge Round before moving on
- The Design Document doesn't need to be perfect, just good enough to start
- It's okay to iterate on the design while implementing, but have a clear starting point

---
Inspired by Garry Tan's gstack `/office-hours` workflow.
