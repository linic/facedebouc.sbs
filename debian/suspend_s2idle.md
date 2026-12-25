# Suspend Debian 13 from the terminal (`s2idle`)

## Goal

Put the computer to sleep from the terminal, keeping the session in RAM, without hibernating.

## Experience: suspend with `s2idle`

```bash
systemctl suspend
```

**Result:** it works. The monitor and the mouse turn off. The fans of the box stay on. Pressing keys on the keyboard several times wakes the computer.

**Explanation:**

- `s2idle` (suspend-to-idle) is a software-only suspend: programs are frozen, devices go into low-power states and the CPUs go idle.
- The fans probably stay on because the machine itself is not powered down. This was not checked further.
- Over SSH, `sudo systemctl suspend` may be needed.

## Which kind of sleep will be used?

```bash
cat /sys/power/mem_sleep
```

The word in brackets is the one in use, for example `[s2idle] deep`.

- `s2idle`: light sleep, described above.
- `deep`: suspend-to-RAM (ACPI S3). Despite its name, it is not hibernation. Everything but the RAM is powered down, so it saves more power.

If `deep` is in the list, this selects it until the next reboot (not tested):

```bash
echo deep | sudo tee /sys/power/mem_sleep
```

## Reference

- [System Sleep States](https://www.kernel.org/doc/html/latest/admin-guide/pm/sleep-states.html), Linux kernel documentation
