# RDS SDR Prototype — GNU Radio

Software Defined Radio (SDR) prototype implementing Radio Data System (RDS) 
encoding/decoding over FM subcarrier using GNU Radio.


## Components
- BPSK modulator/demodulator for RDS subcarrier
- Data encoder and decoder blocks
- Frequency divider and rate enforcer
- Panel interface for system control


## Technologies
GNU Radio · Python · SDR · FM modulation · Digital signal processing


## Context
Research project developed at GRIAL Wireless Networks Research Group, 
Universidad del Cauca (2025–2026).


## Requirements
- GNU Radio 3.8+
- Python 3.x


## Installation
Clone the repository and copy the block files to your GNU Radio custom blocks directory.


## Block descriptions
- `rds_bpsk_demod` — BPSK demodulator for RDS subcarrier recovery
- `rds_data_decoder` — Decodes RDS data groups from bitstream
- `rds_data_encoder` — Encodes input data into RDS format
- `rds_freq_divider` — Frequency divider for pilot tone synchronization
- `rds_rate_enforcer` — Enforces correct sample rate for RDS processing
- 
