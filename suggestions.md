# Proposal: Remove Hecklers Veto! Improve Block/Mute Weighting for Accounts

## Problem Statement

As accounts grow in followers and impressions, they naturally accumulate more blocks and mutes. This includes:

- Blocks from closed-minded users who disagree with a single post
- One-off drama or old interactions
- Coordinated blocking campaigns
- Users who never engaged positively with the account

Currently, raw block/mute counts (and related negative signals like `P(block_author)`) apply heavy negative weight in the Phoenix scorer and ranking. This can unfairly suppress visibility for larger accounts even when overall engagement (likes, replies, reposts) remains strong.

From the current architecture, negative actions like blocks push content down significantly (as noted in the scoring section of the README).

## Proposed Solution

Introduce smarter handling of negative signals, especially blocks/mutes, with these adjustments:

1. **Ratio-based weighting** instead of raw counts  
   - Use `blocks / impressions` or `blocks / followers` (or similar normalization)  
   - High-follower accounts wouldn't be penalized as harshly for the same absolute number of blocks

2. **Time decay on older blocks**  
   - Blocks older than X months (e.g. 6–12) receive reduced weight  
   - Recent blocks retain full strength

3. **Contextual weighting**  
   - Lower weight for blocks from accounts with zero prior positive engagement (likes/replies/reposts) with the author  
   - Treat blocks from low-activity or "closed-minded" profiles (minimal posting, high block rate themselves) as neutral or lightly negative

4. **Mild positive signal option** (optional, more advanced)  
   - For contrarian or high-engagement accounts, a high block ratio from low-engagement users could be interpreted as a weak *positive* virality signal (similar to how controversy can drive reach in healthy discourse).

## Benefits

- Makes the platform more robust against suppression attempts
- Better protects free speech and contrarian voices as they scale
- Still fully respects user blocks for personal filtering (hard filter in the pipeline remains unchanged)
- Aligns with the goal of maximizing healthy engagement over pure "safety"

## Implementation Notes

- This could live primarily in the **Phoenix scorer** and **Home Mixer** filtering/ranking layers
- Minimal performance impact if computed during candidate hydration or as a pre-scoring feature
- Easy to A/B test

## Related Code Areas

- `phoenix/` (scoring and transformer predictions)
- `home-mixer/` (orchestration, filtering, weighted scorer)
- Negative signal handling (`P(block_author)`, `P(mute_author)`, etc.)

Happy to discuss details, provide examples, or help prototype if desired.

---

Submitted by: @GrumpyTechBro  
Date: May 2026
