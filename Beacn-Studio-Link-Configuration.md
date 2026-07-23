When the BEACN Studio PC2 Port is not in Compliance / USB2 mode, the Link channels require PipeWire to run at 96 kHz. Since PipeWire defaults to 48 kHz, Linux systems using the Link channels must be reconfigured accordingly. The following instructions will tell you how to fix this.

> **Note:** Apply this configuration to every Linux machine participating in the link (PC1, PC2, or both, depending on your setup).

## Configuration

1. Create the configuration directory if it doesn't already exist:

```bash
mkdir -p ~/.config/pipewire/pipewire.conf.d
```

2. Create the file `~/.config/pipewire/pipewire.conf.d/10-rates.conf` with the following contents:

```ini
context.properties = {
    default.clock.rate = 96000
}
```

3. Apply the changes by restarting PipeWire:

```bash
systemctl --user restart pipewire
```

Alternatively, reboot your computer.

## Verify

Once PipeWire has restarted, audio should pass correctly across all four link channels.
