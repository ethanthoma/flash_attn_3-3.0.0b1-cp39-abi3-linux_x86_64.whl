# Flash Attention 3 - Pre-compiled Wheel

Pre-compiled Flash Attention 3 wheel for H100 GPUs.

## Build Details
- **CUDA**: 12.6
- **PyTorch**: 2.9.1+cu128
- **Architecture**: sm_90a (H100)
- **Python**: 3.9+ (abi3)
- **Platform**: linux_x86_64
- **Compiled on**: Fir cluster (Alliance Canada)

## Installation

```bash
pip install https://github.com/ethanthoma/flash_attn_3-3.0.0b1-cp39-abi3-linux_x86_64.whl/releases/download/v3.0.0b1/flash_attn_3-3.0.0b1-cp39-abi3-linux_x86_64.whl
```

Or in `pyproject.toml`:

```toml
dependencies = [
  "flash-attn-3 @ https://github.com/ethanthoma/flash_attn_3-3.0.0b1-cp39-abi3-linux_x86_64.whl/releases/download/v3.0.0b1/flash_attn_3-3.0.0b1-cp39-abi3-linux_x86_64.whl"
]
```

## Source

Compiled from [Dao-AILab/flash-attention](https://github.com/Dao-AILab/flash-attention) Hopper branch.
