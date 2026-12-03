# Linux Observation Lab

Learn how computers execute programs, how Linux manages resources, and how machines communicate. The labs teach mechanisms that transfer across Linux distributions. Learn to direct an AI agent by specifying and verifying changes to software you already understand.

## Start here

Send this file and `AGENTS.md` together in a new chat. If the interface requires text, type **Start**. You can begin without choosing a project or knowing any Linux commands.

**For the teaching agent:** When you receive both guides on their own or with “Start,” use the startup instructions in `AGENTS.md` and deliver the first step in this reply. If the learner supplies a checkpoint, resume from it. If they ask a specific question about the files, answer that question.

Keep your project files and checkpoint. To switch chats or agents, send both guides and one sentence giving your project, last verified result, and next open question.

## Reference environment

From the first session, use a minimal Debian Stable VM (currently Debian 13) as the reference machine. Keep your existing workstation and editor. On an Arch Linux host with hardware virtualization, use QEMU/KVM through libvirt and virt-manager. Start with two virtual CPUs, 2 GiB of RAM, a 20 GiB dynamically allocated virtual disk, and NAT networking. Adjust resources for the workload. [Debian release information](https://www.debian.org/releases/trixie/) · [Virtual Machine Manager](https://virt-manager.org/)

Download the official installer for the guest architecture and verify its signed checksum. Install a command-line system on the virtual disk, apply updates, and take a powered-off baseline snapshot. At the guest console, inspect `cat /etc/os-release`, `uname -r`, and `findmnt /` to identify the user space, running kernel, and root filesystem. Continue with the opening lookup lab in your user-owned directory. Preserve existing samples and keep source and lab notes backed up outside the VM. [Debian image verification](https://www.debian.org/CD/verify)

Use this VM for boot, storage, services, and ordinary development. Introduce an RPM-family guest for distribution-specific objectives and Docker when an application benefits from a packaged runtime or isolated dependencies. For a release, build from a clean checkout, record toolchain and dependencies, run automated checks against the intended deployment runtime, then smoke-test the exact release artifact in staging. For a service, verify that the previous working version can be restored before promoting the release.

## Study sequence

Pilot Creative-First with a tiny Python lookup. Use Justice to explain its byte output and Shotts to inspect it from the shell. Read Petzold alongside Justice when you reach digital logic. Introduce C and debugging before CS:APP. Develop data structures and algorithms as your C skills grow. Begin LPIC-1 preparation alongside Ward. Start CCNA practice with the first relevant Kurose and Ross topic. CS:APP and the programming projects can continue alongside either track. Return to Sweigart when you have a lab task worth automating.

## 1. Computer fundamentals

1. **Matthew Justice — *How Computers Really Work: A Hands-On Guide to the Inner Workings of the Machine*.** Begin with binary, hexadecimal, and byte representation. Connect circuits, memory, and instructions to experiments you can reproduce.
2. **Charles Petzold — *Code: The Hidden Language of Computer Hardware and Software*.** Follow the construction of gates, adders, memory, and a processor. Trace a carry through a binary addition and explain how the machine can retain the result.
3. **Randal E. Bryant and David R. O’Hallaron — *Computer Systems: A Programmer’s Perspective* (CS:APP).** Follow a small C program through compilation, assembly, linking, and execution. Reuse it to investigate memory layout, caches, virtual memory, and I/O.

**Milestone.** Predict the bytes a program will read, inspect them in GDB, and identify a machine instruction that operates on their value.

## 2. Linux fundamentals

1. **William Shotts — *The Linux Command Line: A Complete Introduction*.** Learn shell operations as experiments require them. Start with output redirection, use pipelines to inspect results, and script a procedure once you can reproduce it manually.
2. **Brian Ward — *How Linux Works: What Every Superuser Should Know*.** Study devices, storage, boot, processes, and services. Connect each concept to a device, process, or boot record on the Linux system under observation.
3. **LPIC-1 certification.** Use the objectives for exams 101 and 102 to choose Linux labs from the start. Cover IPv4/IPv6 addressing, routes, and DNS during the Linux phase. Practice Debian and RPM package management in disposable environments. Use the published weights to prioritize remaining gaps, including administration topics that daily Arch use may rarely exercise, such as job scheduling, time synchronization, and localization. [Official LPIC-1 objectives](https://www.lpi.org/our-certifications/exam-101-102-objectives/)

**Milestone.** Choose a mounted, block-backed filesystem and trace it to its backing device. If the selected device uses LVM or LUKS, identify the layers actually present and their order. Reconcile the mount source from `findmnt` with the device relationships shown by `lsblk`.

## 3. Networking fundamentals

1. **James F. Kurose and Keith W. Ross — *Computer Networking: A Top-Down Approach*.** Follow an application exchange through transport, IP, and the local link. Identify endpoints, ports, and message order in a packet trace. [Authors’ Wireshark labs](https://gaia.cs.umass.edu/kurose_ross/wireshark.php)
2. **CCNA certification.** Select the official blueprint for the intended exam date. Pair each relevant reading with the skill the objective calls for. For example, after studying Ethernet switching, configure two VLANs and a trunk in a simulator. Diagnose why one VLAN loses connectivity when it is omitted from the trunk, then verify connectivity in both VLANs. Use the same approach across the remaining domains, including wireless, security, and network operations. [Cisco CCNA](https://www.cisco.com/site/us/en/learn/training-certifications/exams/ccna.html)

**Milestone.** In a simulated IPv4 Ethernet network with two subnets connected by a router, predict the destination IP and destination MAC of the first data frame sent toward the remote host. Use the route selected for that destination to identify the next hop. Inspect a frame carrying the IP packet after address resolution. Verify your prediction against the routing table, neighbor entry, and captured frame.

## 4. Programming

1. **C.** Write a program that reads bytes from standard input and prints their hexadecimal values. Feed it the sample files using shell redirection. Keep the return value of `fgetc` in an `int` until you check for `EOF`. On `EOF`, use `ferror` to distinguish a read failure from normal end-of-file. Compare the byte values with `od -An -v -tx1`. The `-v` flag prints repeated rows in full.
2. **Debugging.** Compile the program with debug symbols. Use GDB to stop after a read, inspect the return value, and step through the last loop iteration. Compare an empty file with one-byte inputs containing `00` and `ff`. Both byte values must be processed exactly once.
3. **Data structures.** Build a dynamic array in C. Track its length, capacity, and ownership of allocated memory. Force a resize and verify that every previous value survives in order. Check that allocation sizes fit before multiplying and preserve the original allocation if growth fails.
4. **Algorithms.** Implement linear and binary search on the same sorted array. Count element probes for present and absent keys as input size grows. Explain how binary search uses the ordering of the input.

**Milestone.** Check each search against known answers. An empty array contains no key. In `[2]`, 2 is present and 1 is absent. In `[2, 4, 8]`, test both ends, the middle, and the missing key 6. Then double the sizes of sorted inputs and search for a key above the maximum. Count element probes in both implementations using the same rule (one probe each time an array element is inspected).

**Agent-directed change.** Once the byte reader passes its checks, delegate support for one optional filename. Before handing it over, specify how both input modes should behave. They must produce identical output for the same bytes. A missing file must produce a diagnostic on standard error and a nonzero exit status. Inspect the diff, check valid output against `od`, and use the results to accept the change or request a specific correction.

## 5. Python — automation and selected projects

### 5.1. Primary text

**Al Sweigart — *Automate the Boring Stuff with Python: Practical Programming for Total Beginners*.** Start with file handling, directory traversal, command-line programs, and CSV. Apply each topic to files produced in earlier labs. [Author’s online edition](https://automatetheboringstuff.com/3e/)

**Milestone.** Use Python’s `csv` module to inventory the small, regular sample files you created. Write the report outside the input directory. Record each relative path, byte count, and hexadecimal contents. Check byte counts with `wc -c` and hexadecimal values with `od -An -v -tx1`. Read the CSV back and check that an empty file gives a zero count and a filename containing a comma survives as one field.

**Direct the inventory project.** Start with the byte samples and reference outputs you have already verified. Give the agent the inventory requirement above. As project lead, choose two independently reviewable changes and write a pass/fail example for each before implementation. One workable split is to collect the path, count, and bytes of each sample first, then serialize those records as CSV. Agree on what the second change can assume about the first.

Review and accept or return each diff. After integrating the second change, rerun the first check and read back the report for a fresh sample. Explain which part you would inspect if the byte count were correct in the collected record but wrong in the CSV. This completes the inventory milestone using the same files and expected results.

### 5.2. Selected projects

**Al Sweigart — *The Big Book of Small Python Projects: 81 Easy Practice Programs*.** Use a project when it tests a skill you still need. Skip Numeral Systems if you can already convert and verify unfamiliar byte values in Python. Choose Game of Life when you need practice separating current state from the next update. Read the sample output, attempt the core logic, then compare your implementation with the author’s. [Author’s project index](https://inventwithpython.com/bigbookpython/)

- **Project 52 — Numeral Systems.** Adapt the program to display each byte from the opening lab in decimal, binary, and hexadecimal. Compare the hexadecimal column with `od -An -v -tx1`.
- **Project 13 — Conway’s Game of Life.** Use a three-cell blinker away from the grid edges to check how you update state. A horizontal line becomes vertical after one generation and returns to its original positions after two. Check both generations to catch updates that accidentally mix old and new cell values.

## Opening sessions

1. **Create a municipality lookup.** In the Debian guest, build a Python dictionary for three municipality names using explicit search keys and official display names. The first useful result is that entering `acrelandia` displays `Acrelândia`. Keep the display text intact. A few records and a terminal are enough.
2. **Explain what the lookup stores.** Predict the character and byte counts for the literal `Acrelândia`. Write its UTF-8 bytes without a newline to a lab file. Compare Python’s `len(name)` with `wc -c` and inspect the bytes with `od -An -v -tx1`. With the single precomposed character `â`, expect 10 Unicode code points and 11 bytes. Read the short passage on representation in Justice, then use the result to explain why search keys and display names can serve different purposes.
3. **Direct a small extension.** Specify that entering `saopaulo` must display `São Paulo`. Delegate that change to an agent, review the diff, and exercise both the new key and the original `acrelandia` case. In a later session, use a fresh accented name to predict its UTF-8 length, explain the search/display distinction, and make the corresponding change independently.
4. **Connect to the original byte samples.** In chapter 1 of Justice, read “Bits and Bytes” through “Hexadecimal.” Reuse the samples if already created. In `~/linux-observation-lab/01-bytes/`, use `text.bin` for the two ASCII digits `65` and `value.bin` for a single byte of decimal value 65. Predict the sizes and bytes before inspecting them with `wc -c` and `od -An -tx1`. The expected results are two bytes (`36 35`) and one byte (`41`).
5. **Bit positions and masks.** Read the operator list in the Bash manual’s “Shell Arithmetic” section, focusing on bitwise AND. Predict the result of applying `0xfe` to the byte from `value.bin`, then repeat with decimal 64. On an eight-bit input the mask clears bit 0. The results should be 64 in both cases. The even input distinguishes clearing the bit from subtracting one.

Each weekly session gives one reading, one Linux experiment, and a way to verify the prediction. Keep the inputs and report the observed result so the next session can build on it. [Weekly lab guidelines](AGENTS.md)
