---
name: release-journey-proof
description: "Verify an exact preview or release against a customer journey on phone and desktop before calling the change shipped."
---

# Release Journey Proof

1. Record the candidate revision, expected public URL, approved visual reference, and one observable end state. A preview, a merge and a deployed revision are separate.
2. Replay the same customer task signed out at a narrow phone width and desktop. Try touch, keyboard, reduced motion, and a recoverable interruption. Compare the first screen and exact successful next action; never let an unrelated navigation or status code count as completion.
3. Check that focus remains visible, primary controls do not move unexpectedly, long data stays within the screen, and the user is not asked to re-enter known information.
4. Separate pass, fail, and unverified. Keep the older public release in place when a required gate is not met. Verify the customer route again after normal promotion.

Output: candidate revision, route, device, actions, observed result, missing check, and next step. Use synthetic inputs, not a real payment or customer contact.
