
# Lab 001 — File System Troubleshooting

## Lab Type
Simulated IT help desk ticket

## Objective
Diagnose and resolve a large-file transfer failure while
maintaining compatibility between Windows and macOS.

## Scenario
An employee cannot transfer a 7 GB video file to a 64 GB
USB drive despite having 40 GB of available storage.

## Diagnosis
The drive is likely formatted as FAT32, which limits
individual files to 4 GiB minus one byte.

## Troubleshooting Procedure

1. Open File Explorer.
2. Right-click the USB drive and select Properties.
3. Verify the current file system.
4. Back up the existing data to an approved storage location.
5. Check for hidden files and verify backup integrity.
6. Format the USB drive using exFAT.
7. Restore the original data.
8. Attempt to transfer the 7 GB video file again.
9. Verify read and write functionality on Windows and macOS.

## Expected Result
The large file transfers successfully, existing data is
preserved, and the drive works across both operating systems.

## Lessons Learned
- Available storage does not determine maximum file size.
- FAT32 has individual file-size limitations.
- exFAT supports large files and cross-platform compatibility.
- Data must be backed up and verified before formatting.
- File systems and partition styles are different concepts.

## Skills Demonstrated
- Technical troubleshooting
- File system selection
- Data backup and verification
- Cross-platform compatibility
- Technical documentation

## CompTIA A+ Alignment
220-1202 — Objective 1.1

## Status
Simulated troubleshooting exercise completed.
Physical implementation and testing pending.
