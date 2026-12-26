# asuka4scape SPTM race on iOS 27.2.1 (24B156) — iPhone 14 (iPhone14,7)

Run date: 2026-12-26. Device: iPhone 14 (A15 / t8110), iOS 27.2.1 build 24B156.
Binary built from this branch (auto-run + file logging + SIGBUS recovery; kernel
segment bases updated for the 27.2.1 24B156 kernelcache). Signed with a
distribution cert and installed via pymobiledevice3.

## Result (Documents/asuka.log)

```
[Phase 1] KASLR bypass - scanning user-space RW regions...
[Phase 1] Scanned 38 RW regions, found 58 kernel pointers
[Phase 1] FAILED - could not determine slide
[!] Phase 1 failed (KASLR scanner bases not calibrated for 27.2.1) - continuing to SPTM race phases anyway
[Phase 2] SPTM race sanity check...
[SPTM] Race threads started (core 0 / core 1)
[SPTM] Race threads stopped
[Phase 2] vm_write successes: 369 / 1000 (36.9%), protection faults: 0
[Phase 2] SPTM race CONFIRMED
[Phase 3] Kernel read via sysctl copyout...
[SPTM] Race threads started (core 0 / core 1)
[SPTM] Race threads stopped
[Phase 3] Kernel read CONFIRMED - osversion: 24B156
[!] Stopping before tfp0 phases (no KASLR slide)
```

## Notes

- The SPTM shared-lock race (pmap_protect vs pmap_enter on the same page) is
  still live on iOS 27.2.1 build 24B156 on A15: 369/1000 read-only user-page
  writes succeeded via mach_vm_write, and a kernel `kern.osversion` copyout into
  a read-only page was observed (`24B156`).
- The stock PoC did not handle SIGBUS; a KERN_PROTECTION_FAILURE during a losing
  mach_vm_write kills the process. This branch installs SIGBUS/SIGSEGV handlers
  with sigsetjmp/siglongjmp around each attempt and counts faults.
- Phase 1's user-space kernel-pointer scan did not produce a slide candidate on
  27.2.1 (the segment bases were updated from the 24B156 kernelcache, but the
  scan found no >=2-confirmation candidate). The race phases do not depend on it
  and are run anyway when Phase 1 fails.
- What this gives: PTE write on user-space (TTBR0) read-only pages and kernel
  copyout into read-only pages. It does not by itself write SPTM-protected kernel
  page tables (TTBR1); the upstream project remains stuck at tfp0, which is moot
  on this device because Terminus already provides full kernel R/W
  (KRW PROOF PASS on iPhone14,7 / 24B156).
