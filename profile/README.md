<div align="center">

<img src="https://raw.githubusercontent.com/FebruaryThirty/.github/main/assets/logo.png" alt="FebruaryThirty logo: a calendar page showing February 30" width="128">

# FebruaryThirty

**Home automation built around a Raspberry Pi and Home Assistant.**

Small, self-hosted tools that bring everyday devices into Home Assistant over MQTT, without any cloud.

</div>

## How it fits together

```mermaid
flowchart LR
    AML["AML005<br/>sunrise alarm clock"] -- Bluetooth --> SD
    IR["Infrared remote"] -- IR --> SD
    HTU["HTU21D<br/>temperature & humidity"] -- I2C --> HT
    subgraph Pi["Raspberry Pi · FebruaryThirty"]
        SD["SweetDawn"]
        HT["htu21d"]
    end
    SD -- MQTT --> HA["Home Assistant"]
    HT -- MQTT --> HA
```

## Projects

| Project | What it does | Stack |
|---|---|---|
| [**SweetDawn**](https://github.com/PicselVaot/SweetDawn) | Controls the AML005 sunrise alarm clock over Bluetooth from Linux: background service, CLI, web page, Home Assistant (MQTT) and infrared remote | C · Bluetooth RFCOMM · MQTT |
| [**htu21d**](https://github.com/FebruaryThirty/htu21d) | Publishes an HTU21D temperature and humidity sensor to Home Assistant, with MQTT discovery | Python · I2C · MQTT |

## Contributing

Bug reports, ideas and pull requests are welcome. Start with the
[contributing guide](https://github.com/FebruaryThirty/.github/blob/main/CONTRIBUTING.md), and please follow the
[code of conduct](https://github.com/FebruaryThirty/.github/blob/main/CODE_OF_CONDUCT.md). Security problems are
reported privately, see the [security policy](https://github.com/FebruaryThirty/.github/blob/main/SECURITY.md).

<div align="center">

Maintained by [PicselVaot](https://github.com/PicselVaot) · [picselvaot.fr](https://picselvaot.fr)

</div>
