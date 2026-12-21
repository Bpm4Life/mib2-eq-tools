# MIB2 EQ Tools

Read-only Python inspection tools for the five-band audio research on Harman MIB2 High P4708/MU1409 with an internal amplifier. This is not a calibration tool or a firmware installer.

```sh
python -m unittest -v
python leonlab_cli.py --help
python leonlab_cli.py eq local-sound.bin local-config.bin
```

The existing parser reports five observed tone slots and raw range values. It does not write to files or to a vehicle. The originating [Leon Lab audio notes](https://github.com/Bpm4Life/LEON-LAB/blob/main/research-audio.md) record the reference-vehicle operator's five-band result; it was not an independent acoustic measurement. See [status and roadmap](docs/PROJECT-STATUS.md), [AGENTS.md](AGENTS.md), and the original [MIT license](LICENSE).
