# Tenjin OS

A small operating system built step by step, to learn how operating systems
work from the inside.

- **Architecture:** arm64 (AArch64), on QEMU's `virt` board
- **How it runs:** QEMU inside a Podman container

The first milestone is a kernel that boots, reads what you type, powers off on
`/exit`, and resets on `/reboot`. From there it grows into interrupts, memory
management, scheduling, and user programs.

See the [Roadmap](https://github.com/manish/tenjin/wiki/Roadmap) for the full
30-step plan.

## How we build it

- **Language:** C, with small pieces of arm64 assembly where C can't reach
- **Team:** Manish decides what to build next; Claude writes the code and
  explains the OS concept behind each piece along the way

## License

[MIT](LICENSE)
