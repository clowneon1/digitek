# Digitek IR Remote Control Codes

Repository containing Infrared (IR) remote control codes, CSV databases, and JSON backup configurations for **Digitek** LED Panel Lights (specifically captured from **Digitek DPL-011**, expected to work with other DPL series models that support IR remote control, though untested).

These files are pre-formatted for use with Android IR Blaster applications such as **IR Code Finder**, **IR Plus**, and **IR Remote Blaster**.

---

## 📌 Repository Organization

```
digitek/
├── ircodefinder/
│   └── ircodefinder_digitek dpl011.csv
├── irblaster/
│   └── irblaster_backup_1787742015488.json
├── LICENSE
└── README.md
```

| Folder / File | Description |
| :--- | :--- |
| [`ircodefinder/ircodefinder_digitek dpl011.csv`](ircodefinder/ircodefinder_digitek%20dpl011.csv) | Formatted CSV database of IR codes for **Digitek DPL-011** featuring enhanced button naming and functional color coding. |
| [`irblaster/irblaster_backup_1787742015488.json`](irblaster/irblaster_backup_1787742015488.json) | Backup remote configuration file for IR Blaster applications updated with actual Digitek DPL-011 button codes and timing metadata. |

> **Note on Compatibility:** These codes were verified on the **Digitek DPL-011** LED Panel Light. They should also work with other Digitek DPL models that feature an IR remote receiver, but have not been explicitly tested on all variants.

---

## 🎛️ Digitek DPL-011 Button Mapping

The **Digitek DPL-011** LED Light Panel uses the standard **NEC** IR Protocol (Address: `01FE`).

| ID | Button Label | Hex Code | Decimal Code | Protocol | Color Code | Function Description |
| :-: | :--- | :-: | :-: | :-: | :--- | :--- |
| `1` | **Power** | `01FE807F` | `33456255` | NEC | `Red` | Powers light panel ON / OFF |
| `5` | **Night Mode** | `01FEA05F` | `33464415` | NEC | `Default` | Toggles low brightness night light mode |
| `15` | **Brightness -** | `01FE7887` | `33454215` | NEC | `Default` | Decreases light output intensity |
| `14` | **Brightness +** | `01FE48B7` | `33441975` | NEC | `Default` | Increases light output intensity |
| `16` | **Bright Mode Cycle** | `01FEFF00` | `33488640` | NEC | `Default` | Cycles through brightness preset modes |
| `4` | **Section** | `01FE609F` | `33448095` | NEC | `Default` | Toggles light section / channel group |
| `3` | **Color Temp -** | `01FEC03F` | `33472575` | NEC | `Default` | Shifts color temperature towards Warm |
| `2` | **Color Temp +** | `01FE40BF` | `33439935` | NEC | `Default` | Shifts color temperature towards Cool Daylight |
| `6` | **Auxiliary** | `01FE58A7` | `33446055` | NEC | `Default` | Auxiliary function toggle |

---

## 📲 How to Use

### 1. IR Code Finder (CSV Import)
1. Download or clone this repository.
2. Transfer [`ircodefinder/ircodefinder_digitek dpl011.csv`](ircodefinder/ircodefinder_digitek%20dpl011.csv) to your smartphone.
3. Open **IR Code Finder**.
4. Navigate to **Import / Export** -> **Import CSV File**.
5. Select the CSV file to load the custom button layout and colors.

### 2. IR Blaster App (JSON Restore)
1. Copy [`irblaster/irblaster_backup_1787742015488.json`](irblaster/irblaster_backup_1787742015488.json) to your smartphone.
2. Open **IR Blaster**.
3. Select **Settings** -> **Restore Backup**.
4. Select the JSON file to restore the Digitek DPL-011 remote profile.

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).
